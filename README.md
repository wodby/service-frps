# FRP Server service for Kubernetes on Wodby

Run FRP Server as a reusable Kubernetes application service with Wodby.

This repository defines the Wodby service manifests and operational
configuration for FRP Server.

- [FRP Server service on Wodby](https://wodby.com/services/frps)
- [Browse Wodby services](https://wodby.com/services)
- [Wodby service documentation](https://wodby.com/docs/2.0/services/)
- [Service manifest reference](https://wodby.com/docs/2.0/services/template/)

## Wodby stacks using this service

- [FRP Server application stack](https://github.com/wodby/stack-frps)

## Service overview

| Property | Manifest configuration |
| --- | --- |
| Service name | `frps` |
| Type | Application service |
| Versions | `0` (FRP 0.72) by default |
| Workloads | `main` (Deployment, primary) |
| Containers | `frps` using `wodby/frp` |
| Endpoints | `proxy`: control TCP 7000, proxy HTTP 8080 (main), and dashboard HTTP 7500 |
| Service links | None |
| Application build | Not buildable from application source |
| Certificates | `server`: generated once for the primary route host, valid for 10 years |
| Helm | chart `oci://registry-1.docker.io/wodby/frps`; version `0.3.0` |

## Use this service

Use this service through [FRP Server application stack](https://github.com/wodby/stack-frps), or reference `frps` from a custom
Wodby stack.

A service is a reusable component and does not deploy by itself. The stack
defines its links, settings, versions, resources, and relationship to the rest
of the application.

## Server certificate

FRP Server presents a TLS certificate that Wodby generates once per app
service, together with its own certificate authority (CA). The certificate is
issued for the host of the service's primary route and is kept across
deployments, so clients can verify the server they connect to.

To verify the server, give each FRP client the CA certificate and connect to
the primary route host on the control port. The `FRPS_CA_CERT` environment
variable of the service holds the CA certificate as base64-encoded PEM.

- The certificate is valid for 10 years and is not renewed automatically.
- It is generated for the primary route host at that moment. If the service has
  no primary route then, or the host changes later, clients cannot verify the
  server by that name.
- Deleting the app service deletes the certificate. A new app service gets a
  new certificate and CA, and clients that trust the old CA stop connecting.
- Clients that do not verify the server keep working as before.

## Maintain a custom version

1. Fork this repository.
2. Edit the service manifest and referenced files.
3. Import the repository as a [Git-backed service](https://wodby.com/docs/2.0/services/create/#create-a-git-backed-service).
4. Reference the service from a stack manifest.

Keep service, workload, container, endpoint, link, volume, config, and
derivative names stable unless dependent stacks and app-level overrides are
updated at the same time.

The single `0` option follows the current FRP release; a new FRP release changes its
image tag, not the option, so stacks that list it keep working.

Validate the manifests with:

```bash
wodby service validate-manifest service.yml --org <org-id>
```

See the [service manifest reference](https://wodby.com/docs/2.0/services/template/) and the [managed services index](https://github.com/wodby/services).
