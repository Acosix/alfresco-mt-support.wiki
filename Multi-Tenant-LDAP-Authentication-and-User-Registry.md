This module adds two new authentication subsystems: _mt-ldap_ and _mt-ldap-ad_

These subsystems support configuring one (or more) LDAP servers to act as the authentication system and user registry for a variable number of tenants in an Alfresco system. They use an enhanced configuration mechanism that allows administrators to define global / general settings for all tenants and override specific properties on a per-tenant basis as needed to address specific requirements.

The multi-tenant LDAP authentication subsystems support password-based Share login, HTTP BASIC (WebDAV / AOS), FTP and CMIS authentication. Similar to the default LDAP subsystems they cannot be used for single sign-on (SSO) use cases, e.g. authenticating CIFS.

# Configuration

## Activation

To enable either the _mt-ldap_ or _mt-ldap-ad_ subsystem, simply adapt the authentication chain to include an instance, i.e.
```
authentication.chain=acosix:mt-ldap,alfrescoNtlm1:alfrescoNtlm
```
enables a single _mt-ldap_ instance called _acosix_.

As per the [Alfresco documentation](http://docs.alfresco.com/5.1/tasks/subsystem-classpath.html) you typically configure any custom properties in a custom \*.properties file in the extension classpath. For the instance configured above this would be in _<configRoot>/alfresco/extension/subsystems/Authentication/mt-ldap/acosix/\*.properties_.
As long as you only use a single instance of either _mt-ldap_ and _mt-ldap-ad_ you also use alfresco-global.properties to configure custom properties. Beware that if you have multiple instances or at least one of each configured, any settings in alfresco-global.properties will be used for all the instances.

By default the subsystems are enabled only for the default tenant which also exists on servers without multi-tenancy enabled. If multiple instances of the subsystems are used, each can be configured to serve only a specific subset of the tenants enabled on the system. This can be controlled via the "ldap.enabledTenants" configuration property, i.e.:
```
# list multiple tenants in comma-separated form - "-default-" is special name for the default/global tenant
# note that Alfresco always handles tenants with lower-cased names
ldap.enabledTenants=-default-,firsttenantdomain,secondtenantdomain
```

## Reusable and Tenant-specific Settings

For most configurations the module allows up to three distinct types of expressing a configuration setting:
```
# global, reusable setting for both authentication and synchronization and all tenants
ldap.java.naming.provider.url=ldap://openldap.domain.com:389
# reusable setting for both authentication and synchronization, but only the tenant "myDomain"
ldap.myDomain.java.naming.provider.url=ldap://openldap.domain.com:389
# reusable setting for authentication and all tenants
ldap.authentication.java.naming.provider.url=ldap://openldap.domain.com:389
# setting specific to authentication for the tenant "myDomain"
ldap.authentication.mydomain.java.naming.provider.url=ldap://openldap.domain.com:389
# setting specific to authentication for the default tenant
ldap.authentication.-default-.java.naming.provider.url=ldap://openldap.domain.com:389
```
This example illustrates how it is possible to use a single LDAP subsystem instance to connect to different LDAP servers for different tenants, simply by listing different URLs for individual tenants. The precedence of these settings from most-specific to global is:

1. tenant and usage specific (_ldap.\<use\>.\<tenant\>.xyz_)
1. reusable setting for usage (_ldap.\<use\>.xyz_)
1. reusable tenant setting specific (_ldap.\<tenant\>.xyz_)
1. global reusable setting (_ldap.xyz_)

## Configurable Attribute Mappings

If custom LDAP attributes should be mapped to user and group nodes in Alfresco, the default LDAP subsystems require the modification of the Spring XML files for the user registry. This module simplifies configuration of custom attribute mappings by allowing mappings to be configured via properties. This configuration also allows to configure static default values for specific user / group node properties when an entity does not have a specific attribute in the LDAP server.

The following is an example of how custom person attribute mappings can be configured:
```
# globally set the set of custom person attribute properties we want to map
ldap.synchronization.personAttributeMapping.customMappings=cm:title,cm:description
# restrict the set for the default tenant
ldap.synchronization.-default-.personAttributeMapping.customMappings=cm:title

# map the LDAP displayName/description as the cm:title/cm:description in Alfresco
ldap.synchronization.personAttributeMapping.cm\:title=displayName
ldap.synchronization.personAttributeMapping.cm\:description=description
# map a LDAP title as cm:title for the default tenant
ldap.synchronization.-default-.personAttributeMapping.cm\:title=title
```

## Supported Properties

This module supports all the [configuration properties](http://docs.alfresco.com/5.1/concepts/auth-ldap-props.html) available to configure the out-of-the-box LDAP subsystem. This allows for a simple drop-in switchover.

### Meta

* ldap.enabledTenants (Alfresco always handles tenants with lower-cased names)

### Authentication-only

* ldap.authentication.active
* ldap.authentication.allowGuestLogin
* ldap.authentication.stripTenantDomainForAuthentication
* ldap.authentication.userNameFormat
* ldap.authentication.escapeCommasInBind
* ldap.authentication.escapeCommasInUid
* ldap.authentication.defaultAdministratorUserNames
* ldap.authentication.authenticateFTP

### Synchronization-only

* ldap.synchronization.active
* ldap.synchronization.queryBatchSize
* ldap.synchronization.attributeBatchSize
* ldap.synchronization.groupQuery
* ldap.synchronization.groupDifferentialQuery
* ldap.synchronization.personQuery
* ldap.synchronization.personDifferentialQuery
* ldap.synchronization.groupSearchBase
* ldap.synchronization.userSearchBase
* ldap.synchronization.modifyTimestampAttributeName
* ldap.synchronization.timestampFormat
* ldap.synchronization.userIdAttributeName
* ldap.synchronization.userFirstNameAttributeName
* ldap.synchronization.userLastNameAttributeName
* ldap.synchronization.userEmailAttributeName
* ldap.synchronization.userOrganizationalIdAttributeName
* ldap.synchronization.defaultHomeFolderProvider
* ldap.synchronization.groupIdAttributeName
* ldap.synchronization.groupDisplayNameAttributeName
* ldap.synchronization.groupType
* ldap.synchronization.personType
* ldap.synchronization.groupMemberAttributeName
* ldap.synchronization.enableProgressEstimation
* ldap.synchronization.userAccountStatusProperty
* ldap.synchronization.disabledAccountPropertyValue (LDAP only)
* ldap.synchronization.disabledAccountPropertyValueCanBeNull (LDAP only)

For custom attribute mappings and attribute defaults:
* ldap.synchronization.personAttributeMapping.customMappings
* ldap.synchronization.personAttributeMapping.\<propertyName\>
* ldap.synchronization.groupAttributeMapping.customMappings
* ldap.synchronization.groupAttributeMapping.\<propertyName\>
* ldap.synchronization.personAttributeDefaults.customMappings
* ldap.synchronization.personAttributeDefaults.\<propertyName\>
* ldap.synchronization.groupAttributeDefaults.customMappings
* ldap.synchronization.groupAttributeDefaults.\<propertyName\>


### Generic

* ldap.java.naming.factory.initial
* ldap.java.naming.provider.url
* ldap.java.naming.ldap.factory.socket
* ldap.java.naming.security.protocol (limitation/bug in Alfresco code prevents correct use of usage-specific setting)
* ldap.java.naming.security.authentication
* ldap.java.naming.security.principal
* ldap.java.naming.security.credentials
* ldap.java.naming.read.timeout

The following only affect synchronization at the moment, but may be generic in the future:
* ldap.com.sun.jndi.ldap.connect.pool
* ldap.pooling.com.sun.jndi.ldap.connect.timeout

The following only support global + tenant-specific settings:
* ldap.truststore.path
* ldap.truststore.passphrase
* ldap.truststore.type

The following only support global settings (they are actually global to the JVM - when multiple LDAP subsystems are configured they should use identical settings to avoid inconsistencies):
* ldap.pooling.com.sun.jndi.ldap.connect.pool.authentication
* ldap.pooling.com.sun.jndi.ldap.connect.pool.debug
* ldap.pooling.com.sun.jndi.ldap.connect.pool.initsize
* ldap.pooling.com.sun.jndi.ldap.connect.pool.maxsiz
* ldap.pooling.com.sun.jndi.ldap.connect.pool.prefsize
* ldap.pooling.com.sun.jndi.ldap.connect.pool.protocol
* ldap.pooling.com.sun.jndi.ldap.connect.pool.timeout