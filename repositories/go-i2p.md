# Repository: go-i2p

Go implementation of the I2P Router protocol. Usable with NTCP2, I2CP, and I2PControl

## Open Pull Requests


| Title | Author | Updated | Labels |
|-------|--------|---------|--------|
| [perf: send the messages of a client in order](https://github.com/go-i2p/go-i2p/pull/197) | [WaxySteelWorm](https://github.com/WaxySteelWorm) | 2027-01-01 | *none* |
| [fix: keep message IDs apart from the nonces of clients](https://github.com/go-i2p/go-i2p/pull/196) | [WaxySteelWorm](https://github.com/WaxySteelWorm) | 2027-01-01 | *none* |
| [perf: stop looking up routers all the time when there are enough](https://github.com/go-i2p/go-i2p/pull/195) | [WaxySteelWorm](https://github.com/WaxySteelWorm) | 2027-01-01 | *none* |
| [fix: notice dead NTCP2 connections and reconnect soon after an outage](https://github.com/go-i2p/go-i2p/pull/182) | [WaxySteelWorm](https://github.com/WaxySteelWorm) | 2027-01-01 | *none* |
| [perf: start with the reseed servers that work](https://github.com/go-i2p/go-i2p/pull/166) | [WaxySteelWorm](https://github.com/WaxySteelWorm) | 2027-01-01 | *none* |
| [perf: ask more reseed servers when the first are silent](https://github.com/go-i2p/go-i2p/pull/194) | [WaxySteelWorm](https://github.com/WaxySteelWorm) | 2027-01-01 | *none* |
| [fix: end the wait for inbound connections when the router stops](https://github.com/go-i2p/go-i2p/pull/193) | [WaxySteelWorm](https://github.com/WaxySteelWorm) | 2027-01-01 | *none* |
| [fix: read the SSU2 intro key under its lock](https://github.com/go-i2p/go-i2p/pull/192) | [WaxySteelWorm](https://github.com/WaxySteelWorm) | 2027-01-01 | *none* |
| [fix: don't wait for a connection to answer, ack or flood](https://github.com/go-i2p/go-i2p/pull/187) | [WaxySteelWorm](https://github.com/WaxySteelWorm) | 2027-01-01 | *none* |
| [fix: give a netDb reply to a query that was sent](https://github.com/go-i2p/go-i2p/pull/191) | [WaxySteelWorm](https://github.com/WaxySteelWorm) | 2027-01-01 | *none* |
| [fix: don't limit I2CP lookups that are answered from memory](https://github.com/go-i2p/go-i2p/pull/190) | [WaxySteelWorm](https://github.com/WaxySteelWorm) | 2027-01-01 | *none* |
| [fix: don't let a slow peer hold up relayed traffic](https://github.com/go-i2p/go-i2p/pull/185) | [WaxySteelWorm](https://github.com/WaxySteelWorm) | 2027-01-01 | *none* |
| [perf: answer floodfill lookups from our own store only](https://github.com/go-i2p/go-i2p/pull/186) | [WaxySteelWorm](https://github.com/WaxySteelWorm) | 2027-01-01 | *none* |
| [perf: let the send worker of an idle SSU2 session sleep](https://github.com/go-i2p/go-i2p/pull/180) | [WaxySteelWorm](https://github.com/WaxySteelWorm) | 2027-01-01 | *none* |
| [fix: keep SSU2 sessions open that only send](https://github.com/go-i2p/go-i2p/pull/179) | [WaxySteelWorm](https://github.com/WaxySteelWorm) | 2027-01-01 | *none* |
| [fix: replace tunnels of a full pool before they expire](https://github.com/go-i2p/go-i2p/pull/189) | [WaxySteelWorm](https://github.com/WaxySteelWorm) | 2027-01-01 | *none* |
| [fix: apply the NTCP2 handshake limit per source address](https://github.com/go-i2p/go-i2p/pull/188) | [WaxySteelWorm](https://github.com/WaxySteelWorm) | 2027-01-01 | *none* |
| [fix: hold back a busy peer instead of closing its session](https://github.com/go-i2p/go-i2p/pull/184) | [WaxySteelWorm](https://github.com/WaxySteelWorm) | 2027-01-01 | *none* |
| [fix: read sessions the SSU2 transport opens for itself](https://github.com/go-i2p/go-i2p/pull/183) | [WaxySteelWorm](https://github.com/WaxySteelWorm) | 2027-01-01 | *none* |
| [perf: don't hold a 64 KB buffer for every SSU2 session](https://github.com/go-i2p/go-i2p/pull/181) | [WaxySteelWorm](https://github.com/WaxySteelWorm) | 2027-01-01 | *none* |
| [fix: resend lost messages while an SSU2 session waits for its window](https://github.com/go-i2p/go-i2p/pull/178) | [WaxySteelWorm](https://github.com/WaxySteelWorm) | 2027-01-01 | *none* |
| [test: cut dead checks, fix flaky fixtures and parallelize fuzzing](https://github.com/go-i2p/go-i2p/pull/177) | [WaxySteelWorm](https://github.com/WaxySteelWorm) | 2027-01-01 | *none* |
| [fix: look up the LeaseSet of a silent destination again](https://github.com/go-i2p/go-i2p/pull/164) | [WaxySteelWorm](https://github.com/WaxySteelWorm) | 2026-12-31 | *none* |
| [perf: pick the closest floodfills without copying and sorting the NetDB](https://github.com/go-i2p/go-i2p/pull/172) | [WaxySteelWorm](https://github.com/WaxySteelWorm) | 2026-12-31 | *none* |
| [fix: stop the router while it is still starting](https://github.com/go-i2p/go-i2p/pull/171) | [WaxySteelWorm](https://github.com/WaxySteelWorm) | 2026-12-31 | *none* |
| [fix: load the NetDB when one of its folders is missing](https://github.com/go-i2p/go-i2p/pull/176) | [WaxySteelWorm](https://github.com/WaxySteelWorm) | 2026-12-31 | *none* |
| [perf: start while the NetDB is still loading](https://github.com/go-i2p/go-i2p/pull/175) | [WaxySteelWorm](https://github.com/WaxySteelWorm) | 2026-12-31 | *none* |
| [fix: stop a router that has open connections](https://github.com/go-i2p/go-i2p/pull/174) | [WaxySteelWorm](https://github.com/WaxySteelWorm) | 2026-12-31 | *none* |
| [perf: pick tunnel peers without parsing every RouterInfo again](https://github.com/go-i2p/go-i2p/pull/173) | [WaxySteelWorm](https://github.com/WaxySteelWorm) | 2026-12-31 | *none* |
| [perf: don't wait for the network check before starting](https://github.com/go-i2p/go-i2p/pull/170) | [WaxySteelWorm](https://github.com/WaxySteelWorm) | 2026-12-31 | *none* |
| [perf: count the peers for I2PControl in one pass](https://github.com/go-i2p/go-i2p/pull/169) | [WaxySteelWorm](https://github.com/WaxySteelWorm) | 2026-12-31 | *none* |
| [fix: end SSU2 dials when the transport closes](https://github.com/go-i2p/go-i2p/pull/168) | [WaxySteelWorm](https://github.com/WaxySteelWorm) | 2026-12-31 | *none* |
| [fix: ask the reseed servers when the peer cache is too small](https://github.com/go-i2p/go-i2p/pull/167) | [WaxySteelWorm](https://github.com/WaxySteelWorm) | 2026-12-31 | *none* |
| [fix: stop the NetDB of an I2CP session when it closes](https://github.com/go-i2p/go-i2p/pull/165) | [WaxySteelWorm](https://github.com/WaxySteelWorm) | 2026-12-31 | *none* |
| [fix: try other paths while an acknowledgement is overdue](https://github.com/go-i2p/go-i2p/pull/163) | [WaxySteelWorm](https://github.com/WaxySteelWorm) | 2026-12-31 | *none* |
| [fix: don't let one slow peer hold up the first tunnels](https://github.com/go-i2p/go-i2p/pull/161) | [WaxySteelWorm](https://github.com/WaxySteelWorm) | 2026-12-30 | *none* |
| [fix: start NTCP2 and SSU2 at the same time](https://github.com/go-i2p/go-i2p/pull/158) | [WaxySteelWorm](https://github.com/WaxySteelWorm) | 2026-12-30 | *none* |



## Open Issues


*No open issues*


## Recent Discussions


*No recent discussions*


## Recent Workflow Runs


| Workflow | Branch | Status | Run # | Created |
|----------|--------|--------|-------|---------|
| [pages build and deployment](https://github.com/go-i2p/go-i2p/actions/runs/53289021232) | gh-pages | ✅ Success | 9785 | 2027-01-02 11:10 |
| [Generate and Deploy GitHub Pages](https://github.com/go-i2p/go-i2p/actions/runs/53288951284) | main | ✅ Success | 9802 | 2027-01-02 11:09 |
| [Daily Live Network Integration](https://github.com/go-i2p/go-i2p/actions/runs/53283328576) | main | ✅ Success | 187 | 2027-01-02 10:15 |
| [pages build and deployment](https://github.com/go-i2p/go-i2p/actions/runs/53240109116) | gh-pages | ✅ Success | 9784 | 2027-01-02 03:09 |
| [Generate and Deploy GitHub Pages](https://github.com/go-i2p/go-i2p/actions/runs/53240020281) | main | ✅ Success | 9801 | 2027-01-02 03:08 |
| [Go Tests](https://github.com/go-i2p/go-i2p/actions/runs/53218110872) | perf/send-in-order | ❌ Failure | 899 | 2027-01-01 23:44 |
| [Auto Assign](https://github.com/go-i2p/go-i2p/actions/runs/53218110586) | perf/send-in-order |  | 212 | 2027-01-01 23:44 |
| [Go Tests](https://github.com/go-i2p/go-i2p/actions/runs/53212859261) | fix/message-ids-apart-from-nonces | ✅ Success | 898 | 2027-01-01 22:58 |
| [Auto Assign](https://github.com/go-i2p/go-i2p/actions/runs/53212859179) | fix/message-ids-apart-from-nonces |  | 211 | 2027-01-01 22:58 |
| [Go Tests](https://github.com/go-i2p/go-i2p/actions/runs/53212855585) | perf/stop-endless-router-lookups | ✅ Success | 897 | 2027-01-01 22:58 |



---
*Generated at 2027-01-02 14:55:15*
