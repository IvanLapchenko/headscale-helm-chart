# Important notes!

**1) Imortant env for headscale backend**

```yaml 
    - name: HEADSCALE_DERP_URLS
      value: "https://controlplane.tailscale.com/derpmap/default" 
```

**2) Correct config.yaml**

```yaml
    dns:
      nameservers:
        global:
          - 1.1.1.1
          - 1.0.0.1
        split:
          svc.cluster.local:
            - REPLACE_KUBE_DNS_SERVICE_IP
      magic_dns: false
    server_url: https://REPLACE_API_ADDRESS
    listen_addr: 0.0.0.0:<headscale_backend_port>                        # Default value - 47239
    metrics_listen_addr: 127.0.0.1:<headscale_metrics_port>              # Default value - 9090
    noise:
      private_key_path: /var/lib/headscale/noise_private.key
    prefixes:
      v4: 100.64.1.0/24                                                  # Prefix range - 100.64.0.0/10
    disable_check_updates: true
    database:
      type: sqlite3
      sqlite:
        path: /var/lib/headscale/db.sqlite
    log:
      format: text
      level: info
    derp:
      server:
        enabled: true
        region_id: 999
        region_code: "headscale"
        region_name: "Headscale Embedded DERP"
        stun_listen_addr: "0.0.0.0:3478"
        private_key_path: /var/lib/headscale/derp_server_private.key
      urls:
        - https://controlplane.tailscale.com/derpmap/default
      paths: []
      auto_update_enabled: true
      update_frequency: 24h
```

**3) Set up connection in UI settings**

Settings -> Headscale URL -> `http://<service_name>>:<backend_port>`

*Generate API KEY*

```bash
    kubectl exec -it -n <namespace> deployment/<deployment-name> -- headscale api create
```

Copy this key and paste into:

Settings -> Headscale API Key -> <API-KEY>

**4) Create PreauthKey**

***Create preauthkey through UI***
1) User view -> New User -> Name + Create button
2) Click on User row -> Preauth Keys + -> Change setting as we want -> Create Preauth Key

//OR//

***Create preauthkey through Terminal***
```bash
    kubectl exec -it -n <namespace> deploy/<deployment-name> -- headscale users create <user-name>
    kubectl exec -it -n <namespace> deploy/<deployment-name> -- headscale preauthkeys create -u <user-name>
```
*Save your authorization key*

**5) Connect your device**

```bash
    sudo tailscale up --login-server=<ingress> --auth-key=<PreauthKey> --accept-routes --accept-dns
```

**6) Connect subnet router (SR)**

***6.1) Create RBAC for SR***
```yaml
  apiVersion: rbac.authorization.k8s.io/v1
  kind: Role
  metadata:
    name: plg-tailscale
  rules:
  - apiGroups: [""] # "" indicates the core API group
    resources: ["secrets"]
    # Create can not be restricted to a resource name.
    verbs: ["create"]
  - apiGroups: [""] # "" indicates the core API group
    resources: ["events"]
    verbs: ["get", "create", "patch"]
  ---
  apiVersion: rbac.authorization.k8s.io/v1
  kind: RoleBinding
  metadata:
    name: plg-tailscale
  subjects:
  - kind: ServiceAccount
    name: plg-tailscale
  roleRef:
    kind: Role
    name: plg-tailscale
    apiGroup: rbac.authorization.k8s.io
  ---
  apiVersion: v1
  kind: ServiceAccount
  metadata:
    name: plg-tailscale
```

***6.2) Create Stateful Set***

Pay attention to the envs below:
```yaml
  - name: TS_AUTHKEY
    value: "<preauthkey_for_subnet_router>"  # It would be better to create a separate one
  - name: TS_EXTRA_ARGS
    value: --login-server=http://<service_name>:<headscale_backend_port> --advertise-routes=<ip_range_for_pods>,<ip_range_for_svc> --accept-routes   # e.g. 10.42.0.0/16,10.43.0.0/16
```

You also have to run container as root in order to everything works properly. So add to your spec:
```yaml
  securityContext:
    runAsUser: 0
```


***6.3) Activate device routes for subnet router in headscale UI***

Device view -> <subnet_router_name> -> Device Routes -> "Pending" buttons


**7) Check everything**

Check VPN connection:
```bash
  kubectl get pods -owide
  ping <pod_ip>

  kubectl get svc
  curl -v <svc_ip>
```

Check DNS resolving:
```bash
  kubectl get svc
  curl -v <svc_name>.<svc_namespace>.svc.cluster.local
  nslookup <svc_name>.<svc_namespace>.svc.cluster.local
```

# General notes

**Get cluster dns resolver**
* To set up dns resolving inside a kubernetes cluster you should add:
```bash
      dns:
      nameservers:
        global:
          - 1.1.1.1
          - 1.0.0.1
        split:
          svc.cluster.local:
            - REPLACE_KUBE_DNS_SERVICE_IP
```
Where the IP address is IP of coredns service. In this case it was found using:
```bash
kubectl get svc -A | grep coredns -i
```

**Version issue**
* Consider using client tailscale version >1.82.0, because earlier versions have problems with dns resolving.

**Restart order**
* Always restart your subnet router container after the headscale restart.

***Enjoy***