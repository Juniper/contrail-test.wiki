GracefulRestart test plan is described in this document. More details about the feature itself are in [GracefulRestart wiki](https://github.com/Juniper/contrail-controller/wiki/Graceful-Restart).

Release: 3.1
Qualification: Beta Release (Not FCS)

GracefulRestart has two pieces embedded in it. One is GR Helper mode where in controller keeps routes of all of its bgp peers and xmpp agents even if the session goes down (for certain period). If and when the session comes back up, routes are cleaned up using the standard mark and sweep approach. In this scenario, the control-node itself does not undergo any restart per se.

Second piece is where in control-node itself restarts. In this scenario, with proper advertisements to bgp peers (before restart), one would like to avail the GR helper mode functionality provided by the peer (such as JUNOS-MX).


