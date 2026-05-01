# Sprint Progress

---

## Sprint 1


### Goals

- [x] Detect active connections — FR4
- [x] Correlate connections with processes — FR2
- [x] Recognize malware ports — FR1
- [x] Identify benign sockets — FR3
- [x] Initial project setup
- [x] Light testing

### Feature Status

| Feature | Issue | PR | Status |
|---|---|---|---|
| FR1. Malware Port Recognition | #18 | — | Done |
| FR2. Process Correlation | #19 | — | Done |
| FR3. Benign Socket Detection | #20 | — | Done |
| FR4. Active Connections | #22 | — | Done |

### Feature Details

#### FR1. Malware Port Recognition
- [x] Identify known malicious ports
- [x] Flag suspicious activity

#### FR2. Process Correlation
- [x] Map connections to processes
- [x] Display executable info

#### FR3. Benign Socket Detection
- [x] Recognize safe connections
- [x] Reduce false positives

#### FR4. Active Connections
- [x] Display all connections
- [x] Ensure no omissions

---

### Goals

- [x] Complete advanced network analysis features
- [x] Implement authentication and access control
- [x] Improve reporting and usability
- [x] Finalize performance and reliability requirements
- [x] Complete testing and bug fixing

---

### Feature Status

| Feature | Issue | Status |
|--------|------|--------|
| FR1. Malware Port Recognition | #18 | Done |
| FR2. Process Correlation | #19 | Done |
| FR3. Benign Socket Detection | #20 | Done |
| FR4. Active Connections | #22 | Done |
| FR7. DNS Enrichment | #1 | Done |
| FR8. Data Transfer Tracking | #2 | Done |
| FR9. Plain-English Summary | #3 | Done |
| FR11. Attack Vector Recognition | #9 | Done |
| FR15. Risk Scoring | #6 | Done |
| FR16. SHA-256 Hash | #12 | Done |
| FR17. File Output | #13 | Done |
| FR18. Filtering/Search | #11 | Done |
| FR20. Process Termination | #16 | Done |
| FR21. Authentication & RBAC | #25 | Done |
| FR22. Configurable Risk Scoring | #26 | Done |
| NR1. Readable Reports | #24 | Done |
| NR2. Performance | #4 | Done |
| NR3. Reliability | #7 | Done |
| NR4. Low Performance Impact | #8 | Done |
| NR8. HTML/Markdown Reports | #14 | Done |
| NR9. Encrypted Logs | #17 | Done |

---

### Feature Details

#### Security & Access Control
- [x] Implemented user authentication (FR21)
- [x] Added role-based access control

#### Risk Analysis
- [x] Configurable risk scoring (FR22)
- [x] Attack vector recognition (FR11)

#### Data Processing
- [x] Per-process data tracking (FR8)
- [x] Filtering and search (FR18)

#### Reporting
- [x] Plain-English summaries (FR9)
- [x] HTML/Markdown reports (NR8)
- [x] Readable outputs for nontechnical users (NR1)

#### System Improvements
- [x] Performance optimization (NR2, NR4)
- [x] Continuous reliability (NR3)
- [x] Encrypted log storage (NR9)

## Testing & Bugs

### Unit Testing

- [x] Used PyTest as the testing framework
- [x] Ran individual unit tests
- [x] Ran the full test suite
- [x] Verified all tests passed

### Bug Found

- Missing `netscan_results` folder caused the program to crash when running on a new system.

### Fix / Recommendation

- Recommended that the program automatically create the `netscan_results` directory if it does not already exist.

---

## Notes

- Discord was used for team communication.
- GitHub Issues were used for tracking features and tasks.
- Most major features were completed and closed.
- FR5 was marked as not planned/skipped because the functionality overlapped with existing tracking features.