This module adds two new authentication subsystems: _mt-ldap_ and _mt-ldap-ad_

These subsystems support configuring one (or more) LDAP servers to act as the authentication system and user registry for a variable number of tenants in an Alfresco system. They use an enhanced configuration mechanism that allows administrators to define global / general settings for all tenants and override specific properties on a per-tenant basis as needed to address specific requirements.

# Configuration

## Activation

To enable either the _mt-ldap_ or _mt-ldap-ad_ subsystem, simply adapt the authentication chain to include an instance, i.e.
```
authentication.chain=acosix:mt-ldap,alfrescoNtlm1:alfrescoNtlm
```
enables a single _mt-ldap_ instance called _acosix_.

As per the [Alfresco documentation](http://docs.alfresco.com/5.1/tasks/subsystem-classpath.html) you typically configure any custom properties in a custom \*.properties file in the extension classpath. For the instance configured above this would be in _<configRoot>/alfresco/extension/subsystems/Authentication/mt-ldap/acosix/\*.properties_.
As long as you only use a single instance of either _mt-ldap_ and _mt-ldap-ad_ you also use alfresco-global.properties to configure custom properties. Beware that if you have multiple instances or at least one of each configured, any settings in alfresco-global.properties will be used for all the instances.

By default the subsystems are enabled only for the default tenant which also exists on servers without multi-tenancy enabled. If multiple instances of the subsystems are used, each can be configured to serve only a specific subset of the tenants enabled on the system. This can be controlled via the _ldap.enabledTenants_ configuration property, i.e.:
```
# list multiple tenants in comma-separated form - "-default-" is special name for the default/global tenant
ldap.enabledTenants=-default-,firstTenantDomain,secondTenantDomain
```

## Settings

This module supports all the [configuration properties](http://docs.alfresco.com/5.1/concepts/auth-ldap-props.html) available to configure the out-of-the-box LDAP subsystem. This allows for a simple drop-in switchover.

For most configurations the module allows up to three distinct types of expressing a configuration setting:
```
# global, reusable setting for both authentication and synchronization and all tenants
ldap.java.naming.provider.url=ldap://openldap.domain.com:389
# reusable setting for both authentication and synchronization, but only the tenant "myDomain"
ldap.myDomain.java.naming.provider.url=ldap://openldap.domain.com:389
# reusable setting for authentication and all tenants
ldap.authentication.java.naming.provider.url=ldap://openldap.domain.com:389
# setting specific to authentication for the tenant "myDomain"
ldap.authentication.myDomain.java.naming.provider.url=ldap://openldap.domain.com:389
# setting specific to authentication for the default tenant
ldap.authentication.-default-.java.naming.provider.url=ldap://openldap.domain.com:389
```
This example illustrates how it is possible to use a single LDAP subsystem instance to connect to different LDAP servers for different tenants, simply by listing different URLs for individual tenants. The precedence of these settings from most-specific to global is:

1. tenant and usage specific (_ldap.<use>.<tenant>.xyz_)
1. reusable setting for usage (_ldap.<use>.xyz_)
1. reusable tenant setting specific (_ldap.<tenant>.xyz_)
1. global reusable setting (_ldap.xyz_)

The following lists all the supported (base) properties and maps them to the corresponding name used in the Alfresco documentation. All properties that already start with _ldap.authentication_ or _ldap.synchronization_ only apply to the specific functionality and there is no global setting. Except for _ldap.enabledTenants_, all properties support tenant-specific overrides. In order to define a tenant-specific override, simply insert the name of the tenant immediately after _ldap.authentication_, _ldap.synchronization_ or _ldap_.

| Name | Name in Alfresco documentation | Description |
| :--- | :-- | :-- |
| ldap.enabledTenants | N/A | Defines the set of tenants handled by the subsystem instance |
| ldap.authentication.active | ldap.authentication.active |  |
| ldap.authentication.allowGuestLogin | ldap.authentication.allowGuestLogin |  |
| ldap.authentication.stripTenantDomainForAuthentication | N/A | Defines if the tenant domain suffix should be stripped from the user name before passing it on to the LDAP system for lookup / authentication |
| ldap.authentication.userNameFormat | ldap.authentication.userNameFormat |  |
| ldap.authentication.escapeCommasInBind | ldap.authentication.escapeCommasInBind |  |
| ldap.authentication.escapeCommasInUid | ldap.authentication.escapeCommasInUid |  |
| ldap.authentication.defaultAdministratorUserNames | ldap.authentication.defaultAdministratorUserNames |  |
| ldap.authentication.authenticateFTP | ldap.authentication.authenticateFTP |  |
| ldap.synchronization.active | ldap.synchronization.active|  |
| ldap.synchronization.queryBatchSize | ldap.synchronization.queryBatchSize |  |
| ldap.synchronization.attributeBatchSize | ldap.synchronization.attributeBatchSize |  |
| ldap.synchronization.groupQuery | ldap.synchronization.groupQuery |  |
| ldap.synchronization.groupDifferentialQuery | ldap.synchronization.groupDifferentialQuery |  |
| ldap.synchronization.personQuery | ldap.synchronization.personQuery |  |
| ldap.synchronization.personDifferentialQuery | ldap.synchronization.personDifferentialQuery |  |
| ldap.synchronization.groupSearchBase | ldap.synchronization.groupSearchBase |  |
| ldap.synchronization.userSearchBase | ldap.synchronization.userSearchBase |  |
| ldap.synchronization.modifyTimestampAttributeName | ldap.synchronization.modifyTimestampAttributeName |  |
| ldap.synchronization.timestampFormat | ldap.synchronization.timestampFormat |  |
| ldap.synchronization.userIdAttributeName | ldap.synchronization.userIdAttributeName |  |
| ldap.synchronization.userFirstNameAttributeName | ldap.synchronization.userFirstNameAttributeName |  |
| ldap.synchronization.userLastNameAttributeName | ldap.synchronization.userLastNameAttributeName |  |
| ldap.synchronization.userEmailAttributeName | ldap.synchronization.userEmailAttributeName |  |
| ldap.synchronization.userEmailAttributeName | ldap.synchronization.userEmailAttributeName |  |
| ldap.synchronization.userEmailAttributeName | ldap.synchronization.userEmailAttributeName |  |
| ldap.synchronization.userEmailAttributeName | ldap.synchronization.userEmailAttributeName |  |
| ldap.synchronization.userEmailAttributeName | ldap.synchronization.userEmailAttributeName |  |
| ldap.synchronization.userEmailAttributeName | ldap.synchronization.userEmailAttributeName |  |