In order to provide multi-tenancy support to various areas of Alfresco, this module has had to make some adaptions to out-of-the-box Alfresco beans / components. This page describes these changes and how they may be disabled.

## Enhanced Subsystem Manager / Factory

This module enhances the subsystem manager / factory beans for the _Authentication_ and _Synchronization_ subsystem with a different implementation class. This enhancement is required to allow components inside the subsystem to dynamically access the effective subsystem properties (including any extension overrides) via a Properties object. This especially relevant when placeholders in Spring beans (supported by Alfresco) cannot be used to capture these properties.

The following properties can be overriden with a value of _false_ to disable this enhancement:
* acosix.mtsupport.authentication.enhanceChildApplicationContextManager (required for [Multi-Tenant LDAP/AD](Multi-Tenant-LDAP-Authentication-and-User-Registry))
* acosix.mtsupport.synchronization.enhanceChildApplicationContextManager (required for [Multi-Tenant Synchronization](Multi-Tenant-Synchronization))

## Multi-Tenant Synchronization

In order to support user / group synchronization for multiple tenants, this module removes the default synchronization job, dynamically creates synchronization jobs for each tenant enabled for the synchronization feature and enhances the ChainingUserRegistrySynchronizer with a different implementation class.
The property "acosix.mtsupport.synchronization.enableMultiTenantUserRegistrySynchronization" can be overriden with a value of _false_ to disable this enhancement.