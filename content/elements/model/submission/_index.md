---
title: "<fx-submission>"
date: 2021-12-14T17:41:11+01:00
tags: [elements, model, fx-submission]
---

## Description

Send and receive data.


## Attributes
| Name | Description | Default |
|------|-------------| -------- |
| credentials | sets credentials policy - one of 'omit', 'same-origin' or 'include' | same-origin |
| id | required: id of submission for referral | 'default' |
| ref | XPath reference pointing to the bound node | root node of default instance |
| instance | id of instance when `replace='instance'`. Required when replace='instance' |  |
| into | XPath expr where to insert response nodes into |  |
| mediatype | mediatype of request | 'application/xml' |
| method | http methods GET, POST, PUT, DELETE, url-encoded-post | GET  |
| nonrelevant | handling of non relevant nodes during serialization. Can be one of 'keep', 'empty' or 'remove' | remove  |
| replace | one of 'all', 'download', 'instance', 'target', 'redirect' or 'none' | all  |
|  | 'all' - response replaces the viewport |   |
|  | 'download' - save dialog is shown for response. use `target` attribute to specify filename | |
|  | 'instance' - response replaces the instance given by the `instance` attribute or if not present the default instance |   |
|  | 'target' - response will be attached to element identified by `target` (CSS Selector syntax e.g. '#mydiv')| |
|  | 'redirect' - use response as redirect url. | |
|  | 'none' - response will be ignored. | |
| responsemediatype | mediatype of response | mediatype being used for request |
| serialization | 'none' or 'xml' at this point | xml |
| target | selector in CSS selector syntax. valid only when replace is 'target'.  | |
| targetref | XPath pointing to target node when `replace="instance"` | |
| validate | Boolean to turn validator mode on/off. See [Validation](#validation). | true |

 
## Events
| Name | Description | 
|------|-------------| 
| submit | dispatch before submission takes place |
| submit-error | dispatched if the request returned an error |
| submit-done | dispatched when submission was successfully completed |

## Validation

With `validate="true"` (the default) the submission checks the data it is about to send before the request is made.
If any of that data is invalid (`constraint`, `required`, or an invalid native widget value) the submission is aborted,
no request is sent and `submit-error` is dispatched.

Only the **submitted data** is validated:

* with a `ref`, the node it selects and everything below it
* without a `ref`, the root of the default instance (the first `fx-instance` of the model) - this is the default binding
* an empty `ref=""` behaves exactly like no `ref`. The authoring check flags it; omit the attribute or write `ref="."` instead

Invalid nodes elsewhere - in other parts of the same instance outside the `ref` subtree, or in other instances - do
not block the submission. A request without a body (e.g. `DELETE`) therefore only needs the default instance root
to be valid. Use `validate="false"` to skip validation entirely.

JSON instances have no DOM node to scope to, so a submission using one validates the whole model.

{{% notice note %}}
Scoped validation applies to Fore versions after 5.2.0. Up to and including 5.2.0 the whole model was validated, so an
invalid field anywhere blocked every submission with `validate="true"`.
{{% /notice %}}

## Setting headers

To set headers in submissions there's the `<fx-header>` element. It has to be a direct child of the respective submission and 
has the `name` and `value` attributes to specify the desired header. The `value` attribute can use an XPath to point to the value.
If a plain string is wanted it has to be enclosed within tickles.

Example:
```
<fx-header name="Authorization" value="'auth'"></fx-header>
```

## Special URL Schemes

Beside http, https Fore supports:

  * 'localStore:[key]' to manage data in the browsers' localstorage (supports 'get', 'post', 'delete' and 'consume' methods
  * '#echo' to echo back whatever got sent 
  
## Examples

* [auth]({{% siteparam "demoUrl" %}}auth.html)
* [submission localStore]({{% siteparam "demoUrl" %}}submission-localStore.html)
* [submission serialization]({{% siteparam "demoUrl" %}}submission-serialize.html)
* [submission demo]({{% siteparam "demoUrl" %}}submission1.html)
* [submission demo2]({{% siteparam "demoUrl" %}}submission2.html)
* [submission chaining]({{% siteparam "demoUrl" %}}submission3.html)
* [submission chaining]({{% siteparam "demoUrl" %}}submission4.html)
* [submission with targetref]({{% siteparam "demoUrl" %}}targetref.html)
* [handling credentials]({{% siteparam "demoUrl" %}}submission-credentials.html)



