--- 
title: team_members
hide_title: false
hide_table_of_contents: false
keywords:
  - team_members
  - orgs
  - nvidia
  - infrastructure_as_code
  - configuration_as_data
  - cloud inventory
description: "Query, deploy and manage the team_members resource in the nvidia orgs service using SQL"
custom_edit_url: null
image: /img/stackql-nvidia-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists a <code>team_members</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="team_members" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="nvidia.orgs.team_members" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

`SELECT` not supported for this resource, use `SHOW METHODS` to view available operations for the resource.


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
    <td><a href="#create"><CopyableCode code="create" /></a></td>
    <td><CopyableCode code="insert" /></td>
    <td><a href="#parameter-team_name"><code>team_name</code></a>, <a href="#parameter-email"><code>email</code></a></td>
    <td><a href="#parameter-send_email"><code>send_email</code></a>, <a href="#parameter-idp_id"><code>idp_id</code></a></td>
    <td>Creates a User and add them to a team within the org.</td>
</tr>
<tr>
    <td><a href="#remove"><CopyableCode code="remove" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-team_name"><code>team_name</code></a>, <a href="#parameter-id"><code>id</code></a></td>
    <td></td>
    <td>Removes User from team. (Org Admin or Team Admin Privileges Required).</td>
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
<tr id="parameter-id">
    <td><CopyableCode code="id" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr id="parameter-team_name">
    <td><CopyableCode code="team_name" /></td>
    <td><code>string</code></td>
    <td></td>
</tr>
<tr id="parameter-idp_id">
    <td><CopyableCode code="idp_id" /></td>
    <td><code>string</code></td>
    <td>If the IDP ID is provided then it is used instead of the one configured for the organization</td>
</tr>
<tr id="parameter-send_email">
    <td><CopyableCode code="send_email" /></td>
    <td><code>boolean</code></td>
    <td></td>
</tr>
</tbody>
</table>

## `INSERT` examples

<Tabs
    defaultValue="create"
    values={[
        { label: 'create', value: 'create' },
        { label: 'Manifest', value: 'manifest' }
    ]}
>
<TabItem value="create">

Creates a User and add them to a team within the org.

```sql
INSERT INTO nvidia.orgs.team_members (
email,
email_opt_in,
eula_accepted,
name,
role_type,
role_types,
salesforce_contact_job_role,
user_metadata,
team_name,
send_email,
idp_id
)
SELECT 
'{{ email }}' /* required */,
{{ email_opt_in }},
{{ eula_accepted }},
'{{ name }}',
'{{ role_type }}',
'{{ role_types }}',
'{{ salesforce_contact_job_role }}',
'{{ user_metadata }}',
'{{ team_name }}',
'{{ send_email }}',
'{{ idp_id }}'
RETURNING
activation_token,
nca_role,
request_status,
user,
user_roles
;
```
</TabItem>
<TabItem value="manifest">

<CodeBlock language="yaml">{`# Description fields are for documentation purposes
- name: team_members
  props:
    - name: team_name
      value: "{{ team_name }}"
      description: Required parameter for the team_members resource.
    - name: email
      value: "{{ email }}"
      description: |
        Email address of the user. This should be unique.
    - name: email_opt_in
      value: {{ email_opt_in }}
      description: |
        indicates if user has opt in to nvidia emails
    - name: eula_accepted
      value: {{ eula_accepted }}
      description: |
        indicates if user has accepted EULA
    - name: name
      value: "{{ name }}"
      description: |
        user name
    - name: role_type
      value: "{{ role_type }}"
      description: |
        DEPRECATED - use roleTypes which allows multiple roles
    - name: role_types
      value:
        - "{{ role_types }}"
      description: |
        feature roles to give to the user
    - name: salesforce_contact_job_role
      value: "{{ salesforce_contact_job_role }}"
      description: |
        user job role
    - name: user_metadata
      description: |
        Metadata information about the user.
      value:
        company: "{{ company }}"
        companyUrl: "{{ companyUrl }}"
        country: "{{ country }}"
        firstName: "{{ firstName }}"
        industry: "{{ industry }}"
        interest:
          - "{{ interest }}"
        lastName: "{{ lastName }}"
        role: "{{ role }}"
    - name: send_email
      value: {{ send_email }}
    - name: idp_id
      value: "{{ idp_id }}"
      description: If the IDP ID is provided then it is used instead of the one configured for the organization
      description: If the IDP ID is provided then it is used instead of the one configured for the organization
`}</CodeBlock>

</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="remove"
    values={[
        { label: 'remove', value: 'remove' }
    ]}
>
<TabItem value="remove">

Removes User from team. (Org Admin or Team Admin Privileges Required).

```sql
DELETE FROM nvidia.orgs.team_members
WHERE team_name = '{{ team_name }}' --required
AND id = '{{ id }}' --required
;
```
</TabItem>
</Tabs>
