--- 
title: invocable_functions
hide_title: false
hide_table_of_contents: false
keywords:
  - invocable_functions
  - nvcf_functions
  - nvidia
  - infrastructure_as_code
  - configuration_as_data
  - cloud inventory
description: "Query, deploy and manage the invocable_functions resource in the nvidia nvcf_functions service using SQL"
custom_edit_url: null
image: /img/stackql-nvidia-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>invocable_functions</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="invocable_functions" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="nvidia.nvcf_functions.invocable_functions" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="list"
    values={[
        { label: 'list', value: 'list' }
    ]}
>
<TabItem value="list">

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Datatype</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr>
    <td><CopyableCode code="id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Function id</td>
</tr>
<tr>
    <td><CopyableCode code="version_id" /></td>
    <td><code>string (uuid)</code></td>
    <td>Function version id (wire: versionId)</td>
</tr>
</tbody>
</table>
</TabItem>
</Tabs>

## Methods

The following methods are available for this resource:

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Accessible by</th>
    <th>Required Params</th>
    <th>Optional Params</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr>
    <td><a href="#list"><CopyableCode code="list" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td></td>
    <td><a href="#parameter-visibility"><code>visibility</code></a></td>
    <td>Lists the function and version ids of the invocable functions based on the  bearer token: function versions in ACTIVE or DEGRADING status that pass the  same account and API key resource checks as function invocation. Requires a  bearer token with 'list_functions' scope in the HTTP Authorization header. </td>
</tr>
</tbody>
</table>

## Parameters

Parameters can be passed in the `WHERE` clause of a query. Check the [Methods](#methods) section to see which parameters are required or optional for each operation.

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Datatype</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr id="parameter-visibility">
    <td><CopyableCode code="visibility" /></td>
    <td><code>array</code></td>
    <td>Query param 'visibility' indicates the kind of functions to be included  in the response. </td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="list"
    values={[
        { label: 'list', value: 'list' }
    ]}
>
<TabItem value="list">

Lists the function and version ids of the invocable functions based on the  bearer token: function versions in ACTIVE or DEGRADING status that pass the  same account and API key resource checks as function invocation. Requires a  bearer token with 'list_functions' scope in the HTTP Authorization header. 

```sql
SELECT
id,
version_id
FROM nvidia.nvcf_functions.invocable_functions
WHERE visibility = '{{ visibility }}'
;
```
</TabItem>
</Tabs>
