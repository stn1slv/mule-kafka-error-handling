# Kafka Error Handling for Mulesoft

A comprehensive proof-of-concept demonstrating sophisticated error handling patterns for Kafka message processing in MuleSoft, featuring retry mechanisms, dead letter queues, and configurable error classification.

## Overview

This project showcases an enterprise-grade approach to handling errors in Kafka message processing workflows. It implements a multi-layered error handling strategy that distinguishes between retryable and non-retryable errors, provides automatic retry mechanisms with configurable limits, and ensures no message loss through proper dead letter queue (DLQ) handling.

## Architecture

### Core Components

1. **`main-flow`** - Primary message consumer from `main-topic`
2. **`retry-topic-processing-flow`** - Scheduled batch processor for retry messages
3. **`capture-record-context`** - Captures the event identity (`X-Event-Id`) and the original headers of the consumed record
4. **`processing-logic`** - Calls the processing target with an `Idempotency-Key` header
5. **`retry-logic-flow`** - Error classification and routing logic
6. **`classify-error-flow`** - Configurable error type classification
7. **`mock-target.xml`** - Local mock of the processing target (demo only), see [Error Simulation](#error-simulation)

### Message Flow

```
main-topic → main-flow → processing-logic
                ↓ (on error)
         retry-logic-flow → classify-error-flow
                ↓
    ┌─────────────────┬─────────────────┐
    ▼                 ▼                 ▼
retry-topic       dlq-topic          dlq-topic
(retryable)    (max retries)    (non-retryable)
    ↓
retry-topic-processing-flow
(scheduled batch processing)
```

## Key Features

### 1. Error Classification System

The system categorizes errors into two types based on configuration in [`application.yaml`](src/main/resources/application.yaml):

- **Retryable Errors**: Temporary failures that might succeed on retry. These are explicitly configured in the `retry.retryable-errors` property.
  - `HTTP:TIMEOUT`, `HTTP:CONNECTIVITY`, `HTTP:SERVICE_UNAVAILABLE`
  - `KAFKA:TIMEOUT`, `KAFKA:CONNECTIVITY`
  - `REDELIVERY_EXHAUSTED`

- **Non-Retryable Errors**: Permanent failures that will always fail. Any error **not** listed in the retryable errors list is automatically treated as non-retryable.
  - `HTTP:BAD_REQUEST`, `HTTP:UNAUTHORIZED`, `HTTP:FORBIDDEN`
  - `HTTP:NOT_FOUND`, `TRANSFORMATION`, `VALIDATION`
  - `EXPRESSION`, `SECURITY`

### 2. Multi-Level Retry Strategy

1. **Immediate Classification**: Errors are classified upon first occurrence
2. **Retryable Path**: Messages sent to retry topic with retry count headers
3. **Scheduled Processing**: Batch processing of retry messages every minute
4. **Max Retry Enforcement**: Messages exceeding max attempts go to DLQ
5. **Non-Retryable Path**: Direct routing to DLQ for permanent failures

### 3. Comprehensive Message Tracking

Each message published to `retry-topic` or `dlq-topic` keeps all headers of the original record (for example `Content-Type` and business headers) and adds these headers. If the original record already has one of them, the new value replaces it.

Event identity (set once, then copied unchanged):
- `X-Event-Id`: Stable ID of the original event, see [Delivery guarantees and duplicates](#delivery-guarantees-and-duplicates)
- `X-Original-Topic`, `X-Original-Partition`, `X-Original-Offset`: Coordinates of the original record, for diagnosis

Error metadata (updated on every attempt):
- `X-Retry-Count`: Current retry attempt number
- `X-Original-Error`: Truncated error description (300 chars)
- `X-Error-Type`: MuleSoft error type identifier
- `X-Error-Namespace`: Error namespace
- `X-Full-Error-Type`: Complete error type (namespace:identifier)
- `X-Failure-Reason`: Categorized failure reason
- `X-Timestamp`: Processing timestamp

## Configuration

### Kafka Settings

```yaml
kafka:
  bootstrap-servers: "127.0.0.1:9092"
  consumer:
    main:
      group-id: "consumer-group-1"
      topic: "main-topic"
    retry:
      group-id: "consumer-group-2"  
      topic: "retry-topic"
      poll-timeout: "10"
      recordLimit: "1"
  producer:
    retry-topic: "retry-topic"
    dlq-topic: "dlq-topic"
```

### Retry Configuration

```yaml
retry:
  max-attempts: "3"
  scheduler:
    frequency: "1" # minutes
  retryable-errors: "HTTP:TIMEOUT,HTTP:CONNECTIVITY,HTTP:SERVICE_UNAVAILABLE"
```

### Processing Target and Mock Settings

```yaml
http:                        # processing target, by default the local mock
  host: "127.0.0.1"
  port: "8081"
  path: "/target"
  protocol: "HTTP"
mock-target:
  host: "127.0.0.1"          # loopback only, the mock has no authentication
  port: "8081"
  error-status: "503"        # status for error-country messages: 503 retryable, 400 non-retryable, 200 success
  failures-per-key: "-1"     # calls per Idempotency-Key that fail before success, -1 = always fail
test:
  fail-after-publish: "false" # test-only switch for the duplicate reproduction
```

### Processing Settings

```yaml
processing:
  batch-size: "1000"
  error-country: "XYZ"  # Triggers error condition for testing
```

## Technical Implementation Details

### Tricky Points and Solutions

#### 1. **Avoiding Infinite Retry Loops**

**Challenge**: Preventing newly produced retry messages from being immediately consumed in the same batch.

**Solution**: Timestamp-based filtering in `retry-topic-processing-flow`:
```xml
<when expression="#[attributes.creationTimestamp >= vars.executionTimestamp]">
    <raise-error type="ERROR-HANDLING:MESSAGE-SHOULD-BE-SKIPPED" />
</when>
```

**Why it works**: Messages created during or after the current execution are skipped, ensuring only previously failed messages are processed.

#### 2. Dual Error Classification Logic

**Challenge**: Supporting both full error types (`NAMESPACE:TYPE`) and simple types (`TYPE`) for maximum flexibility while simplifying configuration.

**Solution**: Two-stage DataWeave evaluation where non-retryable is the default:
```dataweave
isNonRetryable: not ((vars.retryableErrors contains vars.fullErrorType) 
                or (vars.retryableErrors contains vars.errorType))
```

**Why it's needed**: Different error conditions may be referenced by simple type or full namespace. By defining only retryable errors, we ensure that any unexpected or unconfigured error is treated safely as non-retryable (fail-fast) rather than being retried unnecessarily.

#### 3. **Batch Processing with Early Termination**

**Challenge**: Efficiently processing retry messages while handling empty topics gracefully.

**Solution**: Controlled iteration with state tracking:
```xml
<foreach doc:name="For Each Consume Attempt">
    <choice doc:name="Check if topic is empty">
        <when expression="#[vars.topicEmpty == false]">
            <!-- Process message -->
        </when>
    </choice>
</foreach>
```

**Benefits**: Avoids unnecessary polling attempts once topic is empty, improving performance.

#### 4. **Error Header Truncation**

**Challenge**: Kafka header size limitations with large error messages.

**Solution**: Intelligent truncation with information preservation:
```dataweave
"X-Original-Error": substring(toString(error.description ++ "\n" ++ 
                   write(error.errorMessage.payload, "application/json")), 0, 300)
```

**Why 300 chars**: Balances information retention with header size constraints.

#### 5. **Separate Consumer Groups**

**Challenge**: Preventing main topic consumption from interfering with retry processing.

**Solution**: Dedicated consumer groups:
- `consumer-group-1`: Main topic processing
- `consumer-group-2`: Retry topic processing

**Benefits**: Independent offset management and processing isolation.

## Error Simulation

The application calls a local mock target (`src/main/mule/mock-target.xml`) that runs inside the same app on `127.0.0.1:8081`. It replaces the external mockbin.io endpoints.

- `POST /target`: Every message is sent here with an `Idempotency-Key` header (the `X-Event-Id`). Messages with `address.country = "XYZ"` (`processing.error-country`) get `mock-target.error-status` for the first `mock-target.failures-per-key` calls of each key. Use `503` for the retryable path and `400` for the non-retryable path. All other calls succeed.
- On success, the mock records one effect per `Idempotency-Key`. A repeated key returns `200` without a new effect.
- `GET /effects` returns `totalEffects` and the calls and effects per key. Add `?key=<X-Event-Id>` to see one key.
- `DELETE /effects` clears the mock stores and the test switch store. Run it before each test run, because offsets start again at 0 when the broker is recreated, so coordinate-based IDs can repeat.

The stores are persistent Object Stores, so they survive an app restart.

## Running the Application

### Prerequisites

- Mule Runtime 4.9+
- Docker
- Java 17

### Setup

1. **Start Kafka and create the topics**:
   ```bash
   docker compose up -d
   ```
   This starts a single-node KRaft broker on `localhost:9092` (the value of `kafka.bootstrap-servers`) and creates `main-topic`, `retry-topic` and `dlq-topic` with one partition each. Check the topics with `docker compose logs kafka-init`.

2. **Deploy Application**: Run in Anypoint Studio or deploy to a runtime.

3. **Stop Kafka**: `docker compose down`. The compose file has no data volume, so this also deletes the topics and the committed offsets. After the next `docker compose up`, offsets start again at 0, so run `curl -s -X DELETE localhost:8081/effects` before the next test, or old keys in the mock make new records look like duplicates.

### Testing

Unit tests (MUnit, no broker needed):

```bash
mvn clean package
```

The suites in `src/test/munit` cover the `X-Event-Id` rule, header propagation to `retry-topic` and `dlq-topic` (including the original record bytes), error classification, the switch to the DLQ after `retry.max-attempts`, `retry-topic-processing-flow` with a mocked `kafka:consume` (counters, the missing-ID warning, the skip rule), and a unit-level version of the duplicate reproduction against the real mock target. Kafka operations are mocked there, so they do not prove the connector behaviour. The integration test is [Duplicate reproduction](#duplicate-reproduction-staging-test).

1. **Send Test Message**:
   ```bash
   echo "$(date +%s%N):{\"id\": $(date +%s%N), \"name\": \"Test\", \"address\": {\"country\": \"XYZ\"}}" | \
   docker exec -i kafka /opt/kafka/bin/kafka-console-producer.sh --topic main-topic --bootstrap-server localhost:9092 \
     --property parse.key=true --property key.separator=:
   ```
   Use any other country for a message that succeeds on the first attempt.

2. **Monitor Topics**:
   ```bash
   # Watch retry topic (clean formatted output with key)
   docker exec -it kafka /opt/kafka/bin/kafka-console-consumer.sh --topic retry-topic --from-beginning --bootstrap-server localhost:9092 \
     --property print.key=true --property print.headers=true --property print.timestamp=true --property headers.separator=" | "

   # Watch DLQ topic (clean formatted output with key)
   docker exec -it kafka /opt/kafka/bin/kafka-console-consumer.sh --topic dlq-topic --from-beginning --bootstrap-server localhost:9092 \
     --property print.key=true --property print.headers=true --property print.timestamp=true --property headers.separator=" | "

   # Watch retry topic (headers and key only, no payload)
   docker exec -it kafka /opt/kafka/bin/kafka-console-consumer.sh --topic retry-topic --from-beginning --bootstrap-server localhost:9092 \
     --property print.key=true --property print.headers=true --property print.value=false \
     --property print.timestamp=true --property headers.separator=$'\n  '
   ```

3. **Check the target**:
   ```bash
   curl -s localhost:8081/effects
   ```

### Header Monitoring

The commands above show your custom error tracking headers:
- `X-Event-Id`: Stable ID of the original event
- `X-Original-Topic`, `X-Original-Partition`, `X-Original-Offset`: Coordinates of the original record
- `X-Retry-Count`: Current retry attempt number
- `X-Error-Type`: MuleSoft error type identifier  
- `X-Failure-Reason`: Categorized failure reason (RETRYABLE_ERROR, NON_RETRYABLE_ERROR, MAX_RETRIES_EXCEEDED)
- `X-Timestamp`: Processing timestamp
- `X-Original-Error`: Truncated error description

Example output:
```
CreateTime:1758033614894 | KEY: 1758033613841880000 | X-Retry-Count:1 | X-Error-Type:SERVICE_UNAVAILABLE | X-Failure-Reason:RETRYABLE_ERROR
{"id": 1, "name": "Test", "address": {"country": "XYZ"}}
```

The format shows: `CreateTime:<timestamp> | KEY: <message-key> | <headers> | <headers>...`

## Delivery guarantees and duplicates

The pattern is at-least-once. A record is acknowledged (its offset is committed) only after it was processed or re-published to `retry-topic` or `dlq-topic`. If the publish succeeds but the commit does not happen (an error after the publish, a crash, a failed commit or a rebalance), the record is read again. The result is a duplicate: two retry records for one event, or one retry record plus one successful reprocessing. The Kafka producer setting `idempotence="true"` does not help here. It only removes duplicates caused by producer retries within one producer session.

The fix is a stable identity for each event, which the target call uses as its idempotency key.

### How `X-Event-Id` is derived

- It is derived once, in `main-flow`, before the first call to the target, in the sub-flow `capture-record-context`.
- If the incoming record has an `X-Event-Id` header, that value is used. Otherwise the value is `<topic>-<partition>-<offset>` of the original record, for example `main-topic-0-42`.
- It is never a random value, because a redelivered record must get the same ID.
- It is copied unchanged, together with `X-Original-Topic`, `X-Original-Partition` and `X-Original-Offset`, to every record published to `retry-topic` and `dlq-topic`. The retry flow reads these headers from the consumed record and does not compute them again.
- The target receives it as the `Idempotency-Key` HTTP header and applies one effect per key.

What it does not cover: original coordinates identify a record, not a business event. If the upstream producer itself writes the same event twice, the two records have different offsets and so different IDs. That case needs an ID from the producer, which is why an upstream `X-Event-Id` header always wins. Coordinate-based IDs are also unique only while the topic exists. If the topic is deleted and created again, offsets start at 0 and IDs repeat.

### Where the duplicate windows are

These answers were measured on 2026-11-29 against a local broker started with `docker compose up` (Kafka 4.1.1), with Mule 4.9.9 and Kafka connector 4.11.0. The app ran in the MUnit embedded runtime with its real flow sources (listener, scheduler, mock target), and nothing was mocked. Offsets were read with `kafka-consumer-groups.sh --describe` every 5 seconds. They match the connector code (`MessageListenerSource`, `ConsumerConnection`, `DefaultMuleConsumer`).

1. **`main-flow` (message listener, `ackMode: AUTO`)**: The offset is committed only when the flow finishes successfully. An error handled by `on-error-continue` counts as success. With `test.fail-after-publish` on, the flow failed right after the publish to `retry-topic`. The offset was not committed, and the same record was delivered again 268 ms later, without a restart. The connector seeks back to the failed record. The duplicate window is the time between the publish and the commit.
2. **`retry-topic-processing-flow` (`kafka:consume`, `ackMode: AUTO`)**: Records are not committed at the end of the scheduler run. In a run that processed two records and then failed on the skip rule, both records were committed (`CURRENT-OFFSET` 2) although the run ended with an error. The connector code commits each record when its `foreach` iteration finishes. The duplicate window is the time between the publish in an iteration and the end of that iteration.
3. **Skip path (`MESSAGE-SHOULD-BE-SKIPPED`)**: The skipped record is not committed. The connector seeks back to it, and it was read again in the next run. In the measured run, each event got exactly one call per attempt (1 main call and 3 retries), so nothing was lost or processed twice. The run still ends with an error in the log, which is expected.

One more limit: the consumers use the connector default `autoOffsetReset: LATEST`. A consumer group without a committed offset starts at the end of the topic, so records written before the group first joins are not read. This matters only on the first start of a new group, for example when `retry-topic` already holds records but `consumer-group-2` has never committed an offset.

To check the offsets yourself, send a few messages and run these commands during and after a scheduler run:

```bash
docker exec kafka /opt/kafka/bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group consumer-group-1
docker exec kafka /opt/kafka/bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group consumer-group-2
```

### Duplicate reproduction (staging test)

This test forces the main-flow duplicate window and checks that the target still sees one effect per original event.

1. Start Kafka:
   ```bash
   docker compose up -d
   ```
2. Set these values in `application.yaml`, start the app, and reset the mock target:
   ```yaml
   mock-target:
     error-status: "503"
     failures-per-key: "1"    # "2" gives two retry records for the same event
   test:
     fail-after-publish: "true"
   ```
   ```bash
   curl -s -X DELETE localhost:8081/effects
   ```
   With the switch on, `main-flow` raises `ERROR-HANDLING:TEST-FAIL-AFTER-PUBLISH` right after the publish to `retry-topic`, once per `X-Event-Id`. The offset is not committed and the record is redelivered.
3. Send one message with the error country:
   ```bash
   echo "k1:{\"name\": \"Test\", \"address\": {\"country\": \"XYZ\"}}" | \
   docker exec -i kafka /opt/kafka/bin/kafka-console-producer.sh --topic main-topic --bootstrap-server localhost:9092 \
     --property parse.key=true --property key.separator=:
   ```
   The log shows `TEST: failing main-flow after publish to retry-topic`, then the same record is processed again.
4. Wait two scheduler runs (about two minutes), so the retry flow processes the retry records.
5. Check the result:
   ```bash
   curl -s localhost:8081/effects
   docker exec kafka /opt/kafka/bin/kafka-console-consumer.sh --topic retry-topic --from-beginning --bootstrap-server localhost:9092 \
     --property print.headers=true --property print.value=false --timeout-ms 10000
   ```

Success condition: `totalEffects` is `1` (the number of original events you sent), there is exactly one key, and it has `effects: 1`. `calls` is higher than 1, which shows that duplicates reached the target. `retry-topic` may hold one or two records with the same `X-Event-Id`. If `totalEffects` is higher than the number of events, the identity is not stable.

Duplicates can also reach `dlq-topic`. Two retry records for the same event have separate retry chains, so if the target keeps failing, both can end in the DLQ. Consumers of `dlq-topic` must deduplicate by `X-Event-Id`, and the target sees more calls than the retry limit suggests. Set `test.fail-after-publish` back to `"false"` after the test.

## Runbook: replaying a record

Replay means publishing a record from `dlq-topic` back to `main-topic` after the cause is fixed.

1. Publish the record again unchanged: the same key, the same body, and the headers `X-Event-Id`, `X-Original-Topic`, `X-Original-Partition` and `X-Original-Offset`. Without `X-Event-Id`, the replay gets a new ID from its new coordinates and the target cannot detect a duplicate. Without the `X-Original-*` headers, they are taken from the replay's own coordinates. Remove `X-Retry-Count` to give the record the full number of retries. For example:
   ```bash
   echo 'X-Event-Id:main-topic-0-42,X-Original-Topic:main-topic,X-Original-Partition:0,X-Original-Offset:42|k1;{"name": "Test", "address": {"country": "XYZ"}}' | \
   docker exec -i kafka /opt/kafka/bin/kafka-console-producer.sh --topic main-topic --bootstrap-server localhost:9092 \
     --property parse.headers=true --property headers.delimiter='|' --property headers.separator=',' \
     --property parse.key=true --property key.separator=';'
   ```
   Do not change the body under the same `X-Event-Id`. Many real idempotent APIs reject a reused key with a different body, or return the earlier response. If the business data must change, it is a new event and needs a new ID.
2. Success means one effect in the target per original event. Check it with:
   ```bash
   curl -s 'localhost:8081/effects?key=main-topic-0-42'
   ```
   `effects` must be `1`. If the event already had an effect before the replay, the replay is a no-op for the target, which is the expected result.

## Monitoring and Observability

### Log Levels

- **INFO**: Normal processing flow and retry statistics
- **WARN**: DLQ routing and max retry exceeded scenarios  
- **ERROR**: Processing failures and error details
- **DEBUG**: Detailed error classification information

### Key Metrics to Monitor

1. **Processing Counters**: Successfully processed, failed, DLQ messages
2. **Retry Patterns**: Retry count distribution and success rates
3. **Error Classifications**: Retryable vs non-retryable error ratios
4. **Batch Performance**: Messages processed per scheduler execution

## Best Practices Implemented

1. **Duplicate-safe target calls**: Every attempt sends the same `X-Event-Id` as the `Idempotency-Key`, so a duplicate record does not cause a second effect in an idempotent target. Kafka delivery itself stays at-least-once.
2. **Message Preservation**: No message loss through comprehensive error handling
3. **Configurable Behavior**: All retry and error classification rules are externalized
4. **Resource Management**: Batch processing prevents resource exhaustion
5. **Observability**: Comprehensive logging and metric collection
6. **Graceful Degradation**: System continues processing even with partial failures

## Extension Points

1. **Custom Error Classification**: Add new error types to configuration
2. **Dynamic Retry Intervals**: Implement exponential backoff in scheduler
3. **Circuit Breaker**: Add circuit breaker pattern for downstream services
4. **Metrics Integration**: Connect to monitoring systems (Prometheus, Grafana)
5. **Alert Integration**: Add notifications for DLQ thresholds

## Dependencies

- **Mule Runtime**: 4.9.9
- **Kafka Connector**: 4.11.0
- **HTTP Connector**: 1.10.5
- **Object Store Connector**: 1.3.4 (mock target and test switch)
- **MUnit**: 3.4.0 (for testing)

## Contributing

When modifying the error handling logic:

1. Test both retryable and non-retryable error paths
2. Verify message headers are preserved correctly
3. Ensure batch processing handles edge cases
4. Update configuration documentation for new error types
5. Add appropriate logging for observability

## License

This is a proof-of-concept project for educational and demonstration purposes.
