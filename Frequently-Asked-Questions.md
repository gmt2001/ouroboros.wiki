**If you can't find a solution here, on the [Usage](Usage) page, or in [Issues](https://github.com/gmt2001/ouroboros/issues), feel free to ask in [Issues](https://github.com/gmt2001/ouroboros/issues)**

### Configuration

#### <a id="configuration-q1">Q:</a> Webhook URLs arent working anymore!
**A:** WEBHOOK_URLS were replaced with NOTIFIERS when we switched to apprise. Please refer to [Notifications](#notifications) for current configuration

### Docker Swarm

#### <a id="swarm-q1">Q:</a> Docker swarm mode reports `No services monitored`
**A:** When the [Swarm](Usage#swarm) mode is enabled, the options [Label Enable](Usage#label-enable) and [Labels Only](Usage#labels-only) are also forced on. You must tag your swarm services with `docker service update --label-add com.ouroboros.enable="true" myService`