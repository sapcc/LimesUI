# @sapcc/limes-ui

## 1.21.7

### Patch Changes

- 83979c7: Adjust check for reasonable commitment size: Small commitment check now checks against remaining PAYG usage instead of total usage

## 1.21.6

### Patch Changes

- 4219066: Commitment size warnings: Add auto acknowledgement option

## 1.21.5

### Patch Changes

- 122bacd: Include a reasonable size check for commitment creation

## 1.21.4

### Patch Changes

- efb0ee9: Remove the display of duplicate unit data for resource bar values

## 1.21.3

### Patch Changes

- eeff06c: Conversions: include one directional warning for storage resource that match to KVM targets
- cf8d9d5: commitment conversion: include the category name to the conversion options to identify the targets properly

## 1.21.2

### Patch Changes

- 2beb596: commitment transfer: Add transfer_status and transfer_started_at information to the display content.

## 1.21.1

### Patch Changes

- 7a6f368: fix: conversion with rounding to only work with resources that originate from a specific category to a specific category; fix: commitment duration display bug where the label would get deleted instead of extracted

## 1.21.0

### Minor Changes

- 9ade61f: Add modal error display support
- 41cf8c1: Add complex commitment conversion (any source amount can be converted - the target amount is rounded down); Add documentationLink configuration option; Fix resource badge display on overview page

### Patch Changes

- 41bbbf7: Fix: remove conversion action restriction for hana instance resources. The conversion is now enabled if any conversions exist.

## 1.20.0

### Minor Changes

- dcbec02: Add new translation strings for clavis, portunus, cinder-premium, etc.

### Patch Changes

- 963dd05: fix quota panel; don't fetch public commitments; Adjust setRefetchProject API parameter on domain / cluster level

## 1.19.0

### Minor Changes

- 8f28e6f: Enable EditPanel for UI viewers, non-view actions are disabled in this case

## 1.18.6

### Patch Changes

- c4e9611: Enable commitment 'add' button for domain/cluster view before manually expanding the project

## 1.18.5

### Patch Changes

- 01308f6: fix: DayPicker now ensures a stable midnight UTC timestamp in UTC- regions

## 1.18.4

### Patch Changes

- a79bdde: fix: react router 8.0.0 update integration

## 1.18.3

### Patch Changes

- 6f4a34a: Cluster UI: Only fetch change affected /domain/:id/projects queries instead of all

## 1.18.2

### Patch Changes

- f8fa94b: add missing service_type attribute to commitment filter

## 1.18.1

### Patch Changes

- e4bbf5a: fix: preserve category and resource filter when navigating to the editpanel or any subroutes

## 1.18.0

### Minor Changes

- a1d27d7: add resource filter for the main page

## 1.17.1

### Patch Changes

- bcf8d0e: fix action modal multiclick bug - implement execution lock

## 1.17.0

### Minor Changes

- d9a0300: Add non standard unit support

## 1.16.0

### Minor Changes

- 0670d23: Add endpoint_services quota display support for endpoints and services resources

### Patch Changes

- 13545ae: An empty conversion list now properly disables the conversion input
- 1f721f1: fix quota info for omitted values
- 7f4fba7: add quota info into resource explanations

## 1.15.4

### Patch Changes

- 5fbd713: add kvm category names

## 1.15.3

### Patch Changes

- 8feaacd: add pnpm setup for the package publish job

## 1.15.2

### Patch Changes

- f8e3591: update excelts to 8.1.1
- 7cf72f0: migrate from npm to pnpm

## 1.15.1

### Patch Changes

- 7c9a97c: hotfix: marketplace modal - project selection handles empty search results properly

## 1.15.0

### Minor Changes

- ab4d945: Include Excel export functionality, inlcude marketplace project selection improvements

## 1.14.1

### Patch Changes

- 298f6a2: kvm resource name support, special units workaround

## 1.14.0

### Minor Changes

- 546364c: Expand project filtering and sorting for Cluster / Domain level; Add a per page pagination selector; Include performance improvements regarding expensive renders

## 1.13.3

### Patch Changes

- 7ebd2a8: Introduce gh-pages. Change local build system to work with the action properly

## 1.13.2

### Patch Changes

- af9ecf7: Cluster/domain level: Expand project caching, add commitment filter

## 1.13.1

### Patch Changes

- 0ad1e74: fix default environment variables to use proper booleans

## 1.13.0

### Minor Changes

- 9b36dc2: Improve the available marketplace actions for the project/domain/cluster UI.

## 1.12.6

### Patch Changes

- 729f68a: disable capacity allocation info for unknown az

## 1.12.5

### Patch Changes

- 11d17dd: restrict forbid autogrowth setting to committable resources

## 1.12.4

### Patch Changes

- 4a8cb21: Fix: Add missing dependency to commitment requery useEffect

## 1.12.3

### Patch Changes

- 9f5bda6: fix usage explanation for unavailable und invalid usage cases

## 1.12.2

### Patch Changes

- d90a155: fix marketplace requeries, fix cluster/domain level navigation errors

## 1.12.1

### Patch Changes

- 471315f: Remove forbid autogrowth setting for resources that are not committable and don't have remaining commitments"

## 1.12.0

### Minor Changes

- 2eef0c5: Add commitment marketplace.

### Patch Changes

- 559f0c9: Fix usage explanation for basic resources from PAYG to usage

## 1.11.0

### Minor Changes

- d495de8: Allow commitment management for resources that previously had commitments enabled but don't have now; add backend naming and capacity allocation to the resource explanations; rearrange max quota and label display at the resources

## 1.10.1

### Patch Changes

- aae7290: Change indicator for additional resource info from an icon to a button.

## 1.10.0

### Minor Changes

- 905e365: update juno to v5, tailwind to v4

## 1.9.0

### Minor Changes

- 4d556a1: Add explanatory info segments for resources and availability zones. Make base quota easier to understand.

## 1.8.1

### Patch Changes

- fcfbb19: fix: table row to add a commitment not visible for resources without commitments

## 1.8.0

### Minor Changes

- ab90643: Upgrade the application to React 19
- 3505cd6: rework resource bars and their value calculation
- 46de594: Domain/Cluster level: Add project filtering by label. Improve clearance for commitment transfer"

### Patch Changes

- a056af4: fix: max_quota visiblity for users without edit permissions. Fix: edit panel display when switching between panels on domain level.
- 7540531: Add resource bar unit test. Checks the behavior for reported 0 value quota

## 1.7.1

### Patch Changes

- 17e862a: fix: max quota edit option to be available in the panel again

## 1.7.0

### Minor Changes

- a813a8b: Add table sorting for commitments

### Patch Changes

- 52b9eea: fix: unit parsing, which now parses provided negative values

## 1.6.1

### Patch Changes

- 93637a5: Fix: add missing tracksQuota property to the Panel component. Fix wrongly displayed quota bar values on usage only resources"

## 1.6.0

### Minor Changes

- 1cc35b2: Allow max-quota edits for resources without the resource having to allow commitments. Do not allow commitment actions for domains that do not allow commitments for the current displayed resource (cluster level change).

## 1.5.1

### Patch Changes

- e6edba7: disable commitment renewal actions on missing permissions
- 0750d2c: Update Juno to 3.0.0

## 1.5.0

### Minor Changes

- 4a00bc4: Add commitment merging to project, domain and cluster level

### Patch Changes

- aa6ec06: Add notification option for planned commitments

## 1.4.0

### Minor Changes

- c58a136: Add commitment renewal

## 1.3.9

### Patch Changes

- d72070e: adjust publish workflow to trigger on true release updates

## 1.3.8

### Patch Changes

- 23f5223: push workflows demand github.ref instead of head_ref

## 1.3.7

### Patch Changes

- 0db108d: updated dependencies

## 1.3.6

### Patch Changes

- c95f3bd: Add changeset.
