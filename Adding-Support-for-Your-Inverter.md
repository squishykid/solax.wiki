To add support for your inverter, we need to know about the API.

For example, the thread [here](https://community.home-assistant.io/t/solax-solar-inverter-setup-guide/48008) and [here](https://community.home-assistant.io/t/solax-hybrid-inverter/22123) shows members of the community figuring out the API for the Solax Hybrid inverters.

They determined the endpoint (`http://10.0.0.100/api/realTimeData.htm`), protocol (HTTP endpoint) and data schema (Datafield:Description... etc).

In summary, the check-list of required information is:

- [ ] Protocol
- [ ] Endpoint
- [ ] Schema

One way to satisfy these requirements is an example script- bash/curl, python, anything goes- and a sample of the response.