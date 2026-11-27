# SliceSLA – Requirements Document

## A. Problem Statement

SliceSLA is a simplified 5G network slicing simulation application. It provides a REST API built with FastAPI that accepts network slice requests with bandwidth, latency and reliability requirements, allocates simulated network resources, and evaluates whether the resulting network performance satisfies the requested Service Level Agreements (SLAs).

## B. Project Objectives

1. Demonstrate resource allocation under constrained network capacity.
2. Implement priority-based resource allocation and admission control.
3. Evaluate SLA compliance using simulated network performance metrics.
4. Expose allocation functionality through a REST API.
5. Visualise resource utilisation, slice allocations and SLA compliance through a dashboard.

## C. Functional Requirements

The application must:

1. Accept multiple network slice requests through a REST API.
2. Validate incoming slice requests and their resource requirements.
3. Support different network slice types (URLLC, eMBB and mMTC).
4. Allocate available network resources according to a defined priority policy.
5. Reject requests when sufficient network resources are unavailable.
6. Simulate network performance, including latency and reliability.
7. Evaluate simulated performance against the requested SLAs.
8. Generate an allocation report containing resource allocations and SLA evaluation results.
9. Display slice allocations, resource utilisation and SLA compliance through a dashboard.
10. Release allocated resources when a slice is deleted.
11. Provide an endpoint to retrieve current network resource utilisation and active slices.

## D. Non-Functional Requirements

### 1. API and Data Format

- All REST API endpoints must use structured JSON request and response payloads.
- The API must use appropriate HTTP status codes.
- API endpoints must be documented through FastAPI's automatic OpenAPI/Swagger documentation.

**Example Request:**

```json
{
  "slice_name": "autonomous-vehicle-control",
  "slice_type": "URLLC",
  "priority": 1,
  "sla_requirements": {
    "bandwidth_mbps": 50.0,
    "max_latency_ms": 5.0,
    "min_reliability_pct": 99.999
  }
}
```

**Example Successful Response:**

```json
{
  "slice_id": "slc-8f92a1b4",
  "slice_name": "autonomous-vehicle-control",
  "slice_type": "URLLC",
  "status": "ALLOCATED",
  "sla_met": true,
  "allocated_resources": {
    "bandwidth_mbps": 50.0,
    "compute_units": 4,
    "priority_queue": "HIGH"
  },
  "simulated_performance": {
    "actual_bandwidth_mbps": 50.0,
    "simulated_latency_ms": 3.8,
    "simulated_reliability_pct": 99.9995
  },
  "sla_evaluation": {
    "bandwidth_satisfied": true,
    "latency_satisfied": true,
    "reliability_satisfied": true,
    "violations": []
  }
  "created_at": "2026-11-28T00:21:00Z"
}
```

### 2. Input Validation and Error Handling

- Invalid, missing or out-of-range parameters must be rejected with descriptive error messages.
- Bandwidth and compute requirements must be positive.
- Latency requirements must be positive.
- Reliability requirements must be within 0–100%, with a minimum greater than zero.
- Priority must be within the supported range of 1–3, where 1 is the highest priority.
- Insufficient network resources must result in a rejected allocation.
- An SLA that cannot be satisfied must be reported as an SLA violation rather than automatically treated as invalid input.

Expected HTTP status codes:

| Scenario | HTTP Status |
|---|---|
| Successful request | 200 / 201 |
| Invalid request parameters | 422 |
| Insufficient network resources | 409 |
| Unexpected server error | 500 |

### 3. Performance and Responsiveness

- Allocation calculations and simulation checks should complete in under 200 ms per request under normal local operating conditions.
- The dashboard should provide responsive feedback when submitting allocation requests.

### 4. Modularity and Testability

- Resource allocation and SLA evaluation logic must be independent of FastAPI routing and dashboard components.
- Core business logic must be independently unit-testable.

### 5. Determinism and Consistency

- Identical requests against identical network states must produce reproducible allocation and simulation results.
- The initial implementation will use deterministic simulation without randomised performance metrics.

### 6. Self-Contained Local Execution

- The application must run locally on a single machine.
- No paid APIs, cloud services, external databases or remote network infrastructure should be required.
- All dependencies must be freely available.

### 7. Concurrency Safety

- Simultaneous allocation requests must not result in resource over-allocation.
- Shared network resource state must be protected against race conditions.

### 8. Maintainability and Documentation

- The application must follow a modular Python project structure.
- Functions and modules should have clear responsibilities.
- API endpoints must be documented using FastAPI's Swagger UI.
- The repository must include setup instructions, API examples, architecture documentation and automated tests.

## E. Out of Scope

The following features will not be implemented in the initial version:

1. **Real 5G Hardware or RAN/Core Integration:** No integration with physical 5G base stations, SDN controllers or packet-forwarding hardware. Network capacity and performance are simulated in memory.

2. **Persistent Database Storage:** No external SQL or NoSQL database. Slice states and allocation history reside in memory and reset when the application restarts.

3. **Authentication and Authorisation:** No user login, API keys, OAuth or role-based access control.

4. **Dynamic Traffic Shaping and Live Packet Routing:** No real-time packet scheduling, QoS enforcement or live network telemetry.

5. **Distributed Clustering:** No horizontal scaling, multiple server instances or distributed state synchronisation.

6. **Billing and Monetisation:** No pricing models, invoicing or SLA penalty calculations.

7. **Machine Learning-Based Allocation:** No predictive models or reinforcement learning. Resource allocation will use a deterministic, rule-based algorithm.