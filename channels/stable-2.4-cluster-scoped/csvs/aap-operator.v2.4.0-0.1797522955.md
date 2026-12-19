# `aap-operator.v2.4.0-0.1797522955`

[← Back to `stable-2.4-cluster-scoped`](../README.md)

| | |
|---|---|
| **Channel** | `stable-2.4-cluster-scoped` |
| **Operator package** | `ansible-automation-platform-operator` |
| **Operator version** | `2.4.0+0.1797522955` |
| **Build date** | 2026-12-17 |
| **Previous CSV** | [`aap-operator.v2.4.0-0.1796922635`](./aap-operator.v2.4.0-0.1796922635.md) |
| **Skip range** | `>=2.0.1-0.1635283332 <2.4.1` |
| **Bundle image** | `registry.redhat.io/ansible-automation-platform/platform-operator-bundle@sha256:562104ed9916721f3993df11302bb5e2acaefe6eabeeeb39648f853edf9f3f81` |
| **Seen in OCP operator indexes** | 4.12, 4.14, 4.16, 4.18–4.20 |

## Container images

| Component | Image | Version | Release | Image Build Date | Digest |
|---|---|---|---|---|---|
| controller | `registry.redhat.io/ansible-automation-platform-24/controller-rhel8` | 4.5.39 | 1796632866 | 2026-12-08 | `sha256:2c566344b7c0` |
| automation-controller-manager | `registry.redhat.io/ansible-automation-platform-24/controller-rhel9-operator` | 2.4 | 202611241003.p2.gbc7aeec.assembly.stream.el9 | 2026-12-17 | `sha256:830d656eb5c3` |
| eda | `registry.redhat.io/ansible-automation-platform-24/eda-controller-rhel8` | 1.0.11 | 1796806939 | 2026-12-10 | `sha256:a430d05f948f` |
| eda-manager | `registry.redhat.io/ansible-automation-platform-24/eda-controller-rhel9-operator` | 2.4 | 202611241003.p2.gbc7aeec.assembly.stream.el9 | 2026-12-17 | `sha256:5269fa192c69` |
| eda_ui | `registry.redhat.io/ansible-automation-platform-24/eda-controller-ui-rhel8` | 1.0.11 | 1796758067 | 2026-12-09 | `sha256:955137454881` |
| ee_minimal | `registry.redhat.io/ansible-automation-platform-24/ee-minimal-rhel8` | 2.0.0 | 1796632866 | 2026-12-09 | `sha256:8361e8b3ef5e` |
| control_plane_ee | `registry.redhat.io/ansible-automation-platform-24/ee-supported-rhel8` | 2.0.0 | 1796632866 | 2026-12-10 | `sha256:403a3f1a89ab` |
| controller_init_container | `registry.redhat.io/ansible-automation-platform-24/ee-supported-rhel8` | 2.0.0 | 1796632866 | 2026-12-10 | `sha256:403a3f1a89ab` |
| ee_supported | `registry.redhat.io/ansible-automation-platform-24/ee-supported-rhel8` | 2.0.0 | 1796632866 | 2026-12-10 | `sha256:403a3f1a89ab` |
| hub | `registry.redhat.io/ansible-automation-platform-24/hub-rhel8` | 4.9.8 | 1796632866 | 2026-12-10 | `sha256:dbc83e801435` |
| automation-hub-manager | `registry.redhat.io/ansible-automation-platform-24/hub-rhel9-operator` | 2.4 | 202611241003.p2.gbc7aeec.assembly.stream.el9 | 2026-12-17 | `sha256:a9bed28c805c` |
| hub_web | `registry.redhat.io/ansible-automation-platform-24/hub-web-rhel8` | 4.9.8 | 1796758067 | 2026-12-10 | `sha256:0c4045f6df33` |
| ansible_ai_connect | `registry.redhat.io/ansible-automation-platform-24/lightspeed-rhel8` | 2.4.260325 | 1796632866 | 2026-12-09 | `sha256:a1b055cd0b2f` |
| ansible-lightspeed-manager | `registry.redhat.io/ansible-automation-platform-24/lightspeed-rhel9-operator` | 2.4 | 202611241003.p2.gbc7aeec.assembly.stream.el9 | 2026-12-04 | `sha256:0b51640c1801` |
| platform-resource-manager | `registry.redhat.io/ansible-automation-platform-24/platform-resource-rhel9-operator` | 2.4 | 202611241003.p2.gbc7aeec.assembly.stream.el9 | 2026-12-04 | `sha256:8a0dfd2751a1` |
| ansible_job_runner_image | `registry.redhat.io/ansible-automation-platform-24/platform-resource-runner-rhel8` | 2.4 | 1796230907 | 2026-12-09 | `sha256:ba1aa1dbd2e9` |
| (operator bundle) | `registry.redhat.io/ansible-automation-platform/platform-operator-bundle` | 2.4 | 2.4 | 2026-12-17 | `sha256:562104ed9916` |
| kube-rbac-proxy | `registry.redhat.io/openshift4/ose-kube-rbac-proxy-rhel9` | v4.18.0 | 202611210142.p2.gf72b2ec.assembly.stream.el9 | 2026-11-21 | `sha256:9a08e062cd2e` |
| ansible_ai_connect_postgres | `registry.redhat.io/rhel8/postgresql-15` | 1 | 1796880683 | 2026-12-10 | `sha256:ed4e1bd38838` |
| controller_postgres | `registry.redhat.io/rhel8/postgresql-15` | 1 | 1796880683 | 2026-12-10 | `sha256:ed4e1bd38838` |
| eda_postgres | `registry.redhat.io/rhel8/postgresql-15` | 1 | 1796880683 | 2026-12-10 | `sha256:ed4e1bd38838` |
| hub_postgres | `registry.redhat.io/rhel8/postgresql-15` | 1 | 1796880683 | 2026-12-10 | `sha256:ed4e1bd38838` |
| controller_redis | `registry.redhat.io/rhel8/redis-6` | 1 | 1796881217 | 2026-12-10 | `sha256:9ae34c27f9f2` |
| eda_redis | `registry.redhat.io/rhel8/redis-6` | 1 | 1796881217 | 2026-12-10 | `sha256:9ae34c27f9f2` |
| hub_redis | `registry.redhat.io/rhel8/redis-6` | 1 | 1796881217 | 2026-12-10 | `sha256:9ae34c27f9f2` |
| controller_init_projects_container | `registry.redhat.io/ubi8/ubi-minimal` | 8.10 | 1796806939 | 2026-12-09 | `sha256:732ff27c1d7f` |
| eda_init_container | `registry.redhat.io/ubi8/ubi-minimal` | 8.10 | 1796806939 | 2026-12-09 | `sha256:732ff27c1d7f` |
| hub_init_gpg_container | `registry.redhat.io/ubi8/ubi-minimal` | 8.10 | 1796806939 | 2026-12-09 | `sha256:732ff27c1d7f` |

## Image pull specs

<details><summary>All 19 image references (for mirroring)</summary>

```text
registry.redhat.io/ansible-automation-platform-24/controller-rhel8@sha256:2c566344b7c0aa157487e77fd3d9f90e00bb1c910c94f3c1f6596d5f2cb72e12
registry.redhat.io/ansible-automation-platform-24/controller-rhel9-operator@sha256:830d656eb5c376d0bf4285a48cac986438029e60bb1b881c6bf8164d2f72db7e
registry.redhat.io/ansible-automation-platform-24/eda-controller-rhel8@sha256:a430d05f948f9c9c47896153bdc3f49c6cc5cdcac6978dd34f276cd1c8c85b40
registry.redhat.io/ansible-automation-platform-24/eda-controller-rhel9-operator@sha256:5269fa192c69ac30ad524c0df7775c1fec60d25116b7fe4b92341aba78980432
registry.redhat.io/ansible-automation-platform-24/eda-controller-ui-rhel8@sha256:9551374548812d9cafea9ecb3a08107d08bd27933c37be185a21a58a5142858c
registry.redhat.io/ansible-automation-platform-24/ee-minimal-rhel8@sha256:8361e8b3ef5efffe7e35dfd6df8587889dd8e6f5fe1ed1b5f49f7505ca6364b3
registry.redhat.io/ansible-automation-platform-24/ee-supported-rhel8@sha256:403a3f1a89ab2564ae8cdd6f1c0ee56018ad894f124c10386d67dea6c04b3084
registry.redhat.io/ansible-automation-platform-24/hub-rhel8@sha256:dbc83e8014351950ec85a7199b86678dc430839d8e7930266ea7eca6f8825c88
registry.redhat.io/ansible-automation-platform-24/hub-rhel9-operator@sha256:a9bed28c805cbcb5d3e3885e77640760e168160f82b3c309ae7d2d48cfbe026a
registry.redhat.io/ansible-automation-platform-24/hub-web-rhel8@sha256:0c4045f6df33fe59c852cba17105327ad123520a3690a49c5ef78d32b8b03df8
registry.redhat.io/ansible-automation-platform-24/lightspeed-rhel8@sha256:a1b055cd0b2f63a9876f107fc3fda91160657691ed7c0ee6f32653da9b34a61e
registry.redhat.io/ansible-automation-platform-24/lightspeed-rhel9-operator@sha256:0b51640c18013e61ebaacf2033e56cea2a7ac42f79e22a3d768fd260ae7a535e
registry.redhat.io/ansible-automation-platform-24/platform-resource-rhel9-operator@sha256:8a0dfd2751a15c8db070251ad5a63f6747ae86d84305595ee0fb3c573bee2c0f
registry.redhat.io/ansible-automation-platform-24/platform-resource-runner-rhel8@sha256:ba1aa1dbd2e90d885a0d9b1166c545c3cf61446eebb5176315cc9fddaaf4abd8
registry.redhat.io/ansible-automation-platform/platform-operator-bundle@sha256:562104ed9916721f3993df11302bb5e2acaefe6eabeeeb39648f853edf9f3f81
registry.redhat.io/openshift4/ose-kube-rbac-proxy-rhel9@sha256:9a08e062cd2e37964769f622fd2bf52b1f998e920e13173e1747adef083104fb
registry.redhat.io/rhel8/postgresql-15@sha256:ed4e1bd38838c9fee72086560611496b9657c5d4b67ce8ce48873897359fda18
registry.redhat.io/rhel8/redis-6@sha256:9ae34c27f9f2ae9cf69fb3e8dc06d104faa725c5111ce17c661c428ae12f1f94
registry.redhat.io/ubi8/ubi-minimal@sha256:732ff27c1d7fcb9e94a7cc828efaa9c71d4c0345929bf566952a70a309b2aea9
```

</details>
