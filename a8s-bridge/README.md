# A8S bridge

Some clusters cannot reach the Jenkins server directly, for example because a firewall blocks port 30843, or because
their provider drops the traffic between two of its own networks. They reach Argo CD and Harbor through Cloudflare:

```
cluster  ->  Cloudflare  ->  a8s-bridge on the Jenkins server  ->  Argo CD (30843) and Harbor (443)
```

**In the clusters there is nothing to do.** A8S tests the direct way when it connects a cluster to Argo CD, and
installs its side of the bridge by itself if it is needed. The owner can change that in A8S: Clusters > Argo CD
connection > Automatic, Always on or Off.

## The Jenkins server

This side exists once for all clusters. `/etc/a8s-bridge/` holds `config.yml` (see `server-config.yml`) and
`credentials.json`, the secret of the Cloudflare tunnel `a8s-bridge`. Never put that file on GitHub.

```bash
sudo docker logs --tail 20 a8s-bridge     # what it is doing
sudo docker restart a8s-bridge            # after changing config.yml
```

### On a new Jenkins server

On a PC that is signed in to Cloudflare (`cloudflared tunnel login`), get the secret of the existing tunnel:

```bash
cloudflared tunnel token --cred-file credentials.json a8s-bridge
```

Copy `credentials.json`, and `server-config.yml` as `config.yml`, to `/etc/a8s-bridge/` on the new server. Then:

```bash
sudo chgrp -R 65532 /etc/a8s-bridge && sudo chmod 750 /etc/a8s-bridge && sudo chmod 440 /etc/a8s-bridge/credentials.json
sudo docker run -d --name a8s-bridge --restart unless-stopped --network host --memory 200m \
  -v /etc/a8s-bridge:/etc/cloudflared:ro cloudflare/cloudflared:2026.12.2 tunnel --config /etc/cloudflared/config.yml run
```

Stop the container on the old server, so the traffic does not go to both.

### Without the bridge

Set `A8S_BRIDGE_ARGOCD_HOST` and `A8S_BRIDGE_HARBOR_HOST` to an empty value for the service a8s-cluster. Then A8S
only connects directly.
