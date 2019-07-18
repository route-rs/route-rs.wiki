# What happened last week?

- Set up meetup day
- Added `AsyncElementLink`
- Created simple packet generators
- Figured out `Task` wakeup notification between `AsyncElementLink` ends.
- Set up Github Webhooks

# What are we doing this week?

- Getting members up-to-speed
- Assigning work
- Discussing blockers

# Potential blockers?
- 

# Action Items

- [x]  Discuss properties of the meetup (What should it be used for, how long, where to meet, how often, etc)
- [x]  Educate potential contributors on Rust's Future model, and Tokio
- [x]  Define POC goals for the project
- [x]  Choose a task management tool
    - Github Issues/Wiki/etc.
- [x]  Audit finished work
- [x]  Enumerate existing work
- [ ]  Prioritize existing work (Blocks POC vs Nice-To-Have, etc)
- [x]  Choose Github workflow
    - Create feature branches of the form `<name>-<feature>` . Then you can submit a PR into `master` and get someone knowledgable to review it.
    - No direct commits to master.

POC needs:

- Layer 3 compliant? router
- Milestones:
    - uplink/downlink to NIC
    - needs to work on ubuntu or something
    - human readable graph config, not necessarily through editor
- Client Needs
    - NAT table
    - Stateful Firewall
    - Routing logic
    - Just plug into wall and work
    - DHCP/IPv6 router advertisements
- Library Needs
    - Packet structure
    - Link to network card, in and out
    - Splitting and Joining capabilities
    - Asynchronous elements
    - Basic transformation elements
        - Just the ones in the Click paper
    - State-tracking elements/actors/agents
        - Could represent NAT table, IP table

## Current Tasks

- Investigate the relationship between `mio` and `tokio::reactor` so we can user defined polling events. (Already handled through `Task.notify`)
- Expand the `AsyncElement` implementation to support multiple outputs. This would include building functions with some way to map Enum outputs to their respective `AsyncElementProvider`s (see PR 3).
- Create simple macros to define `ElementLink`s and `AsyncElementLink`s based on simpler expressions.
- Create a test suite of dummy router configurations, and test utilities to generate different kinds of input, and verify that all packets were transformed correctly and sent to egress.
- Investigate "basic transformation elements"
- Inestigate state tracking elements/actors/agents.
- *enumerate XDP io crate tasks*
- Define Packet type
- Create `netif` crate
- Create `netif` drivers. AF Packet, pcap, AF XDP
- Generating example pipelines w/o branching.
- Improve logging capabilities through Tokio trace or middleware.
- Set up build agent to refuse PRs if tests dont pass
- Set up organization for project so we can have better access rights.
- Change directory structure to contain io and graph-generator subcrates
- Figure out how to update a commit to a Github pull request... Sanely
- *enumerate graph editor tasks*
