# Lifecycle Manager Frequently Asked Questions

This page contains all the answers to frequently asked questions regarding Lifecycle Manager, if you wish to contribute then please reach us or open up a new [GitHub discussion](https://github.com/kyma-project/lifecycle-manager/discussions/new?category=q-a)!

### How can I disable the reconciliation of the Kyma Module?
There are two ways to influence the reconciliation of specific resources by the Lifecycle Manager:
- To disable the reconciliation of a Kyma resource please refer to [this document](https://github.com/kyma-project/lifecycle-manager/blob/main/docs/technical-reference/api/kyma-cr.md#operatorkyma-projectio-labels). This will disable all the Kyma-level operations such as enabling or disabling a module.
- To disable the reconciliation of a specific Kyma Module deployment please refer to [this document](https://github.com/kyma-project/lifecycle-manager/blob/main/docs/technical-reference/api/manifest-cr.md#metadatalabels). This will stop all the Lifecycle Manager actions on a Kyma Module deployed in SKR.


