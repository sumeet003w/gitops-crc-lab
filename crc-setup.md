# CRC GitOps lab setup

## Prerequisites

- CRC/OpenShift Local is running.
- The Argo CD Community Operator is installed.
- The `argocd-sample` Argo CD instance is in `openshift-operators`.
- Run the commands below while logged in as a cluster administrator.

## Configure Dex

In the `argocd-sample` ArgoCD YAML, configure:

    spec:
      sso:
        provider: dex
        dex:
          openShiftOAuth: true

Keep any other existing settings under `spec` and `sso`.

## Give the operator permission to create service-account tokens

    oc create role argocd-dex-token-creator \
      --verb=create \
      --resource=serviceaccounts/token \
      -n openshift-operators

    oc create rolebinding argocd-dex-token-creator \
      --role=argocd-dex-token-creator \
      --serviceaccount=openshift-operators:argocd-operator-controller-manager \
      -n openshift-operators

## Configure Argo CD administrators

    oc adm groups new argocd-admins
    oc adm groups add-users argocd-admins kubeadmin

In the `argocd-sample` ArgoCD YAML, configure:

    spec:
      rbac:
        defaultPolicy: 'role:readonly'
        policy: |
          g, argocd-admins, role:admin
        scopes: '[groups]'

## Allow Argo CD to manage the application project

Create the project if it does not already exist:

    oc new-project gitops-demo

Then label it:

    oc label namespace gitops-demo \
      argocd.argoproj.io/managed-by=openshift-operators

## Create the Argo CD application

- Application name: hello-gitops
- Argo CD project: default
- Repository: this GitHub repository
- Revision: HEAD
- Path: .
- Destination cluster: https://kubernetes.default.svc
- Destination namespace: gitops-demo
- Sync policy: Manual
