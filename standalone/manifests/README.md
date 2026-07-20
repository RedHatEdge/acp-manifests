# ACP Manifests
This directory contains example manifests that can be used for various purposes: tuning a cluster, installing standard services, disk partitioning, post-install jobs, and more.

These are provided as examples, and may require customization depending on target hardware or desired configuration.

To leverage them, simply copy and customize the manifests into your installation directory, then use `openshift-install` to create the desired installation media.

## Manifests vs. Openshift
There are two possible locations for manifests that will be consumed by `openshift-install`: `manifests` and `openshift`. These live within your installation directory, but have different purposes.

Example layout:
```
install/
├── manifests
│   └── cluster-network-mtu.yaml
└── openshift
    └── 100-monitoring.yaml
```

### Manifests
This directory contains the manifests required to bootstrap the cluster, and are applied by the cluster version operator. Only the core set of APIs will be available. This should only be used for tweaking the core cluster setup.

### Openshift
This directory can be used to apply manifests after the core cluster has been bootstraped. More APIs will be available, so things like operator subscriptions and node configurations will work. Most manifests should live here.

## Using the Manifests for a Standalone Install
To ensure the manifests are consumed when creating installation media, copy the desired manifests from their sub-directories to the correct parent directory, such as `manifests` or `openshift`, customize if needed, then create the installation media:
```
# Refer to the openshift-install command according to your needs - below are two examples:
openshift-install agent create image --dir=standalone/
opensihft-install agent create pxe-files --dir=standalone/
```

## Manifests
The following is information about what manifests live where:
| Directory | Description |
| -- | -- |
| manifests | Contains manifests that are safe to apply as the cluster is rendered |
| openshift/config | Contains manifests related to disk partitioning and general setup |
| openshift/tuning | Contains manifests related to platform tuning |
| openshift/standard-services | Contains manifests related to deploying the standard services onto the platform |
| openshift/post-install | Contains jobs that apply manifests after the cluster is (mostly) installed |

> Note:
>
> `openshift-install` does not recursively read directories under `/manifests` or `/openshift` - place all desired manifests directly into the correct directory.
