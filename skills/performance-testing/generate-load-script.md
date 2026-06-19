---
skill: generate-load-script
domain: performance-testing
trigger: /generate-load-script
version: 1.0.0
description: >
  Generate a complete, parameterised load test script in k6, JMeter, or Gatling
  from NFRs and endpoint definitions. Includes all four scenario types: baseline,
  load, stress, and endurance.
---

# Skill: Generate Load Script

## Invocation
```
/generate-load-script --tool <k6|jmeter|gatling> --nfr "<X RPS at Yms P95>"
```
Or describe the endpoint and NFRs in natural language.

## What This Skill Produces
1. **Executable load test script** in the chosen tool
2. **Test data CSV** — template for parameterisation
3. **Run instructions** — exact CLI commands to execute each scenario
4. **Thresholds configuration** — pass/fail criteria embedded in the script

## Required Context (ask if not provided)
- Target endpoints: HTTP method, URL path, request body schema, auth mechanism
- NFRs: target RPS (or concurrent users), P95 latency SLA, max error rate %
- Think times: average time between user actions (default: 1 second)
- Test data: any dynamic values that must be parameterised (user IDs, search terms, tokens)
- Environment: base URL, any required headers or auth tokens

## Script Generation: k6 (Default)

```javascript
// ============================================================
// Load Test: <System Name> — <Scenario Name>
// NFR: <X> RPS at P95 < <Y>ms, error rate < <Z>%
// Generated: <date>
// ============================================================

import http from 'k6/http';
import { check, sleep, group } from 'k6';
import { SharedArray } from 'k6/data';
import { Rate, Trend } from 'k6/metrics';

// Custom metrics
const errorRate = new Rate('error_rate');
const transactionDuration = new Trend('transaction_duration', true);

// Test data parameterisation
const users = new SharedArray('users', () => JSON.parse(open('./data/users.json')));

export const options = {
  scenarios: {
    baseline: {
      executor: 'constant-vus',
      vus: 1,
      duration: '5m',
      tags: { scenario: 'baseline' },
    },
    load: {
      executor: 'ramping-vus',
      startVUs: 0,
      stages: [
        { duration: '2m', target: <TARGET_VUS> },   // ramp up
        { duration: '10m', target: <TARGET_VUS> },  // steady state
        { duration: '2m', target: 0 },              // ramp down
      ],
      tags: { scenario: 'load' },
      startTime: '6m',  // after baseline
    },
    stress: {
      executor: 'ramping-vus',
      startVUs: 0,
      stages: [
        { duration: '5m', target: <TARGET_VUS * 3> },  // ramp to 3x
        { duration: '5m', target: 0 },
      ],
      tags: { scenario: 'stress' },
      startTime: '21m',  // after load
    },
  },
  thresholds: {
    http_req_duration: [
      { threshold: 'p(95)<500', abortOnFail: false },   // NFR P95 threshold
      { threshold: 'p(99)<1000', abortOnFail: false },
    ],
    http_req_failed: [{ threshold: 'rate<0.01', abortOnFail: true }],
    error_rate: ['rate<0.01'],
  },
};

// Auth helper — replace with your auth mechanism
function getAuthToken(user) {
  const res = http.post(`${__ENV.BASE_URL}/auth/token`, JSON.stringify({
    username: user.email,
    password: user.password,
  }), { headers: { 'Content-Type': 'application/json' } });

  check(res, { 'auth: status 200': (r) => r.status === 200 });
  return res.json('access_token');
}

export function setup() {
  const user = users[0];
  return { token: getAuthToken(user) };
}

export default function (data) {
  const user = users[__VU % users.length];
  const headers = {
    'Content-Type': 'application/json',
    'Authorization': `Bearer ${data.token}`,
  };

  group('<Transaction Group Name>', () => {
    const startTime = Date.now();

    // Step 1: <action>
    const res1 = http.get(`${__ENV.BASE_URL}/<endpoint>`, { headers });
    check(res1, {
      '<transaction>: status 200': (r) => r.status === 200,
      '<transaction>: response time OK': (r) => r.timings.duration < 500,
    });
    errorRate.add(res1.status !== 200);

    sleep(1);  // think time

    transactionDuration.add(Date.now() - startTime);
  });
}

export function handleSummary(data) {
  return {
    'results/summary.json': JSON.stringify(data, null, 2),
    stdout: textSummary(data, { indent: ' ', enableColors: true }),
  };
}
```

## Run Commands
```bash
# Baseline scenario
k6 run --env BASE_URL=https://staging.example.com --env SCENARIO=baseline script.js

# Load scenario (all scenarios in sequence)
k6 run --env BASE_URL=https://staging.example.com script.js

# With output to InfluxDB/Grafana
k6 run --out influxdb=http://localhost:8086/k6 script.js
```

## Test Data Template (data/users.json)
```json
[
  { "id": 1, "email": "perf-user-001@test.com", "password": "TestPass123!" },
  { "id": 2, "email": "perf-user-002@test.com", "password": "TestPass123!" }
]
```
Generate minimum 1000 users before any load test run.
