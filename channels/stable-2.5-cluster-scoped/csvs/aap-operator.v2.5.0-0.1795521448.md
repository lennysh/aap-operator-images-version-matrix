# `aap-operator.v2.5.0-0.1795521448`

[← Back to `stable-2.5-cluster-scoped`](../README.md)

| | |
|---|---|
| **Channel** | `stable-2.5-cluster-scoped` |
| **Operator package** | `ansible-automation-platform-operator` |
| **Operator version** | `2.5.0+0.1795521448` |
| **Build date** | 2026-11-24 |
| **Previous CSV** | [`aap-operator.v2.5.0-0.1793872138`](./aap-operator.v2.5.0-0.1793872138.md) |
| **Skip range** | `>=2.4.0-0.1727259094 <2.5.1` |
| **Bundle image** | `registry.redhat.io/ansible-automation-platform/platform-operator-bundle@sha256:43769d3c761d9b9cdaa668e31dabf42aecdf291a711a24fb01fb1f39a9592eb8` |
| **Seen in OCP operator indexes** | 4.12, 4.14, 4.16, 4.18–4.20 |

## Container images

| Component | Image | Version | Release | Image Build Date | Digest |
|---|---|---|---|---|---|
| automation-controller-container | `registry.redhat.io/ansible-automation-platform-25/controller-rhel8` | 4.6.36 | 1794244899 | 2026-11-11 | `sha256:44900cb5de1e` |
| automation-controller-operator-container | `registry.redhat.io/ansible-automation-platform-25/controller-rhel9-operator` | 2.5 | 202611030126.p2.gbc7aeec.assembly.stream.el9 | 2026-11-08 | `sha256:b128a7982506` |
| automation-eda-controller-container | `registry.redhat.io/ansible-automation-platform-25/eda-controller-rhel8` | 1.1.23 | 1794244899 | 2026-11-10 | `sha256:582b7a9f6d39` |
| automation-eda-controller-operator-container | `registry.redhat.io/ansible-automation-platform-25/eda-controller-rhel9-operator` | 2.5 | 202611030126.p2.gbc7aeec.assembly.stream.el9 | 2026-11-08 | `sha256:7cf5364f0d81` |
| automation-eda-ui-container | `registry.redhat.io/ansible-automation-platform-25/eda-controller-ui-rhel8` | 1.1.23 | 1794313724 | 2026-11-11 | `sha256:7ea1eeed9dce` |
| ee-minimal-rhel8-container | `registry.redhat.io/ansible-automation-platform-25/ee-minimal-rhel8` | 2.0.0 | 1794244899 | 2026-11-11 | `sha256:036b574e8ab5` |
| ee-supported-rhel8-container | `registry.redhat.io/ansible-automation-platform-25/ee-supported-rhel8` | 2.0.0 | 1795196953 | 2026-11-24 | `sha256:c9c0c4b7e6cd` |
| automation-gateway-proxy-container | `registry.redhat.io/ansible-automation-platform-25/gateway-proxy-rhel8` | 2.5.10 | 1794244899 | 2026-11-10 | `sha256:d28244e22fa8` |
| automation-gateway-container | `registry.redhat.io/ansible-automation-platform-25/gateway-rhel8` | 2.5.20260923 | 1794244899 | 2026-11-10 | `sha256:c1c534eca618` |
| automation-gateway-operator-container | `registry.redhat.io/ansible-automation-platform-25/gateway-rhel9-operator` | 2.5 | 202611030126.p2.gbc7aeec.assembly.stream.el9 | 2026-11-08 | `sha256:491891f9f1d0` |
| automation-hub-container | `registry.redhat.io/ansible-automation-platform-25/hub-rhel8` | 4.10.19 | 1794244899 | 2026-11-10 | `sha256:0547ec0c05dc` |
| automation-hub-operator-container | `registry.redhat.io/ansible-automation-platform-25/hub-rhel9-operator` | 2.5 | 202611030126.p2.gbc7aeec.assembly.stream.el9 | 2026-11-08 | `sha256:37ad318c945d` |
| automation-hub-web-container | `registry.redhat.io/ansible-automation-platform-25/hub-web-rhel8` | 4.10.19 | 1794313724 | 2026-11-11 | `sha256:8f24abd37ac2` |
| ansible-lightspeed-chatbot-container | `registry.redhat.io/ansible-automation-platform-25/lightspeed-chatbot-rhel8` | 2.5.260325 | 1774368033 | 2026-03-25 | `sha256:a79a6ac47a03` |
| ansible-lightspeed-container | `registry.redhat.io/ansible-automation-platform-25/lightspeed-rhel8` | 2.5.20261009 | 1794244899 | 2026-11-11 | `sha256:9237b843ad4d` |
| ansible-lightspeed-operator-container | `registry.redhat.io/ansible-automation-platform-25/lightspeed-rhel9-operator` | 2.5 | 202611030126.p2.gbc7aeec.assembly.stream.el9 | 2026-11-08 | `sha256:9437e52c9917` |
| platform-resource-operator-container | `registry.redhat.io/ansible-automation-platform-25/platform-resource-rhel9-operator` | 2.5 | 202611030126.p2.gbc7aeec.assembly.stream.el9 | 2026-11-08 | `sha256:aded4e91f08d` |
| platform-resource-runner-container | `registry.redhat.io/ansible-automation-platform-25/platform-resource-runner-rhel8` | 2.5 | 1794244899 | 2026-11-11 | `sha256:532317db9aa1` |
| (operator bundle) | `registry.redhat.io/ansible-automation-platform/platform-operator-bundle` | 2.5 | 2.5 | 2026-11-24 | `sha256:43769d3c761d` |
| kube-rbac-proxy-container | `registry.redhat.io/openshift4/ose-kube-rbac-proxy-rhel9:v4.18` | v4.18.0 | 202610271721.p2.gf72b2ec.assembly.stream.el9 | 2026-10-27 | `sha256:dcf51417d04e` |
| postgresql-15-container | `registry.redhat.io/rhel8/postgresql-15:1` | 1 | 1794315639 | 2026-11-10 | `sha256:4d373d63ba46` |
| redis-6-container | `registry.redhat.io/rhel8/redis-6:1` | 1 | 1794314485 | 2026-11-10 | `sha256:671381c8a2a7` |
| ubi8-minimal-container | `registry.redhat.io/ubi8-minimal:latest` | 8.10 | 1794244899 | 2026-11-09 | `sha256:95689582e591` |

## Image pull specs

<details><summary>All 23 image references (for mirroring)</summary>

```text
registry.redhat.io/ansible-automation-platform-25/controller-rhel8@sha256:44900cb5de1e142519e87292e46a6fa84f5645f2de3319a34b60f9fa2e5f004a
registry.redhat.io/ansible-automation-platform-25/controller-rhel9-operator@sha256:b128a79825062234ab910134f7bc1e70d068be0bedd8084b5d8af155f6b43750
registry.redhat.io/ansible-automation-platform-25/eda-controller-rhel8@sha256:582b7a9f6d3975167942ca47e9a829f368b0f89c93a7d91aac1068629f7593d1
registry.redhat.io/ansible-automation-platform-25/eda-controller-rhel9-operator@sha256:7cf5364f0d811259a14b94d9be3b54037e8a8056a73be71f9300fa61c4ded61a
registry.redhat.io/ansible-automation-platform-25/eda-controller-ui-rhel8@sha256:7ea1eeed9dcef75847b60ec1164d285f3a4e8ec7454ff6a5330e21ba98705a9b
registry.redhat.io/ansible-automation-platform-25/ee-minimal-rhel8@sha256:036b574e8ab59c6e95049345c2beaeddfbffd1f04b0c8b26b260f7cef950f362
registry.redhat.io/ansible-automation-platform-25/ee-supported-rhel8@sha256:c9c0c4b7e6cdd21a6239223ef070599385acd8bb32f6dfc26124d303345685e9
registry.redhat.io/ansible-automation-platform-25/gateway-proxy-rhel8@sha256:d28244e22fa82ab7608f123aff871715f2baf319b7fa96b6ea8acc9e5ad28342
registry.redhat.io/ansible-automation-platform-25/gateway-rhel8@sha256:c1c534eca6182eac4d22e021eba7af0f72b12162c05e2206f8b02aecfbe014a9
registry.redhat.io/ansible-automation-platform-25/gateway-rhel9-operator@sha256:491891f9f1d08d1b9e9d015dfb169c3bd21dd039813dc34304757c5174a63bdf
registry.redhat.io/ansible-automation-platform-25/hub-rhel8@sha256:0547ec0c05dc5ca6402b3bff2328ee769ae4dcd4a4052c0d7ffb45912c0bff30
registry.redhat.io/ansible-automation-platform-25/hub-rhel9-operator@sha256:37ad318c945d85feb29c1f0860ea26ac337acfbdf5ea622883556faa6562a766
registry.redhat.io/ansible-automation-platform-25/hub-web-rhel8@sha256:8f24abd37ac236b08406e153a4f96ffef042435729c8480bd1e9e21b5a0e778d
registry.redhat.io/ansible-automation-platform-25/lightspeed-chatbot-rhel8@sha256:a79a6ac47a035d8ef64d78f49f9c7c423c02ef6b5474608d0490ea49b076c941
registry.redhat.io/ansible-automation-platform-25/lightspeed-rhel8@sha256:9237b843ad4ded3023bbb2db10596a5ef78fd40d98fbe2fafaabf069c74a88a9
registry.redhat.io/ansible-automation-platform-25/lightspeed-rhel9-operator@sha256:9437e52c99173e242202313afcd0b48501605261d2a59de6951b4d12201360fd
registry.redhat.io/ansible-automation-platform-25/platform-resource-rhel9-operator@sha256:aded4e91f08d3142589a2b3e468dea446e8c075f8d8be78ccc0a0bbe01ba5cee
registry.redhat.io/ansible-automation-platform-25/platform-resource-runner-rhel8@sha256:532317db9aa186e946cf148398ad5962eee3118ca40eb13202046a32e6d1c896
registry.redhat.io/ansible-automation-platform/platform-operator-bundle@sha256:43769d3c761d9b9cdaa668e31dabf42aecdf291a711a24fb01fb1f39a9592eb8
registry.redhat.io/openshift4/ose-kube-rbac-proxy-rhel9:v4.18@sha256:dcf51417d04e0f0f1d0efe25d12f764ddea07f0401bd6fd668a9547dcc92ec9a
registry.redhat.io/rhel8/postgresql-15:1@sha256:4d373d63ba46d73718834171fafcb5c101ffc53fa999352dfd60da447f085112
registry.redhat.io/rhel8/redis-6:1@sha256:671381c8a2a70353f787e8c2d8c04d48350a2f5a7ad59981216b33225b6daff0
registry.redhat.io/ubi8-minimal:latest@sha256:95689582e591ea3490d7d4da6f240e1b5138dacc5883cc87057750b7eaabafc2
```

</details>
