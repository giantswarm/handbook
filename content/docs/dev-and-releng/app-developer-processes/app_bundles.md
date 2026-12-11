---
title: "App Bundles"
weight: 20
classification: public
---

## Overview

An App Bundle is a Helm chart that deploys a group of apps as one app, to the user and to the system. Instead
of the resources of one application, it renders one Flux `OCIRepository` and one Flux `HelmRelease` per bundle
member, optionally with the ConfigMaps and Secrets that hold their values. helm-controller then installs each
member like any other Flux `HelmRelease`.

Some bundles, for example `auth-bundle`, still render App CRs, which app-operator installs. New bundles are
Flux-style, and only a Flux-style bundle supports [reservations of a bundle member](#reservations-of-a-bundle-member).

For example, `security-bundle` groups the security apps.

## Naming Convention

It has been decided for App Bundles to carry the `-bundle` prefix in order to distinguish them from regular apps, see
the [PDR](https://intranet.giantswarm.io/docs/product/pdr/008_app_bundle_naming/).

## Creating a new App Bundle

Base a new App Bundle on a Flux-style bundle, for example [security-bundle](https://github.com/giantswarm/security-bundle).

An app bundle, beyond its fancy name, is nothing more than a regular Helm chart. Whatever Helm offers for chart
creation can be used when creating a bundle. The requirements below come from the way members are deployed
and tested, not from Helm.

## Installing an App Bundle

A Flux-style bundle goes into the GitOps repo as an `OCIRepository` and a `HelmRelease`. The bundle takes
`clusterID`, and its member `HelmRelease`s use the `<clusterID>-kubeconfig` Secret of the cluster.

The installation of a bundle that renders App CRs is in the
[public docs](https://docs.giantswarm.io/tutorials/fleet-management/app-platform/app-bundle/). That page covers
App CR bundles only.

## Members

The bundle lists its members in `values.yaml`, under `apps.<key>`. This example is from `security-bundle`:

```yaml
# values.yaml
apps:
  falco:
    appName: falco
    chartName: falco
    catalog: giantswarm
    dependsOn:
      cilium: true
      kyverno-crds: true
    createNamespace: true
    enabled: false
    version: 0.15.0
```

A member that is disabled by default, like `falco` here, can still be reserved: the reservation check
renders the bundle with that member enabled.

For each enabled member, the bundle renders:

- an `OCIRepository` that serves the member chart from `chartName` at `version`,
- a `HelmRelease` that takes its chart from that `OCIRepository` with `spec.chartRef`.

## Requirements

A bundle must meet these requirements:

- It is Flux-style: one `OCIRepository` and one `HelmRelease` per member, no App CRs.
- Each member is an `apps.<key>` entry in `values.yaml`, and its `chartName` is the member chart. A bundle with
  one member uses the same shape.
- Each member `OCIRepository` carries the label `bundle.giantswarm.io/member-chart: <chartName>`. Only the
  `OCIRepository` carries it, not the member `HelmRelease`.
- The `OCIRepository` of the bundle itself, in the GitOps repo, takes the bundle version from `spec.ref.tag` or
  `spec.ref.semver`, not from `spec.ref.digest`.
- The bundle chart can be pulled with no credentials, as devctl reads the registry anonymously.
- The URL of each member `OCIRepository` is the path where the CI of the member chart pushes the dev builds of
  its branches. A reservation changes only `spec.ref`.

An excerpt of the member `OCIRepository` template, inside the loop over `apps`. `$appName` adds the cluster
prefix, which `dependsOn` relies on:

```yaml
{{- $appName := include "app.name" (dict "app" .appName "cluster" $.Values.clusterID "ns" $.Release.Namespace) }}
apiVersion: source.toolkit.fluxcd.io/v1
kind: OCIRepository
metadata:
  labels:
    bundle.giantswarm.io/member-chart: {{ .chartName }}
  name: {{ $appName }}
  namespace: {{ $.Release.Namespace }}
spec:
  url: oci://gsoci.azurecr.io/charts/giantswarm/{{ .chartName }}
  ref:
    tag: "{{ .version }}"
```

## User Values

Each bundle member needs to be configurable. The bundle takes the values under `userConfig.<key>`,
renders them into a ConfigMap or a Secret per member, and the member `HelmRelease` reads it with
`spec.valuesFrom`. This relies heavily on Helm templating, so take care, and ideally add test coverage for it.

```yaml
userConfig:
  trivy:
    configMap:
      values:
        trivy:
          networkPolicy:
            enabled: true
```

A bundle that renders App CRs differs in two points: each child App CR needs the label
`giantswarm.io/managed-by: <bundle release name>`, and it takes `userConfig.<key>.configMap.values` as a YAML
string (`values: |`), not as a map. See the [public docs](https://docs.giantswarm.io/tutorials/fleet-management/app-platform/app-bundle/)
for the rest.

## Reservations of a bundle member

A developer can test the dev build of one bundle member on a testing management cluster without a dev release
of the bundle: the reservation finds the member `OCIRepository` by the `bundle.giantswarm.io/member-chart`
label and points it at the dev builds of a branch. So a bundle that misses the label, or renders App CRs, does
not support it. See [Reservations](https://intranet.giantswarm.io/docs/dev-and-releng/how-to-deploy-to-a-management-cluster/reservations/#bundle-members).
