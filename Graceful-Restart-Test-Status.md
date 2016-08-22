**Test Status**

* [Setup: 1 controller node  and ~35 VMs in each of the 2 compute nodes](http://10.84.13.20:8080)
* [Tentative test plan in here](https://github.com/Juniper/contrail-test/wiki/Graceful-Restart)

***GR helper enabled***

* config_wait_time: 5s
* event: service contrail-vrouter-agent restart
* New pings (new flows): Works after ~9s (100% loss before that)
* running successful ping: minimal impact
*   123654 packets transmitted, 123210 received, 0.36% packet loss, time 38600ms

***GR helper disabled***

* config_wait_time: Not configured
* event: service contrail-vrouter-agent restart
* New pings (new flows): Works after ~8s (100% loss before that)
* running successful ping: 9s Loss
  127266 packets transmitted, 126763 received, 0.40% packet loss, time 39803ms

Few crashes seen at different times when "service contrail-vrouter-agent restart" was executed

* [Only with production contrail-vrouter-agent binary, in IndexVector<MplsLabel>::Update, raised new bug 1615149](https://bugs.launchpad.net/juniperopenstack/+bug/1615149)
* [With debug contrail-vrouter-agent binary in Pkt0Interface::InitControlInterface, existing issue raised in 2015-12-23](https://bugs.launchpad.net/juniperopenstack/+bug/1528806)
* [Only with production contrail-control binary, fixed via new bug 1614770](https://bugs.launchpad.net/juniperopenstack/+bug/1614770)

Found couple of memory leaks in contrail-vrouter-agent process

* [~90 bytes in AgentPath::ReorderCompositeNH, raised new bug 1615147](https://bugs.launchpad.net/juniperopenstack/+bug/1615147)
* [40K+ bytes in DnsHandler::HandleDefaultDnsRequest raised new bug 1615730](https://bugs.launchpad.net/juniperopenstack/+bug/1615730)
