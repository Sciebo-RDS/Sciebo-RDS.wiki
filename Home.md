Welcome to the Sciebo-RDS wiki!

Here we find things.

In some instances hugepages for postgres seem to be a problem and it needs *two* config changes to disable it.
First, we need to create a ConfigMap which is then given to postgres:

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: pg-sample-config
data:
  postgresql.conf.sample: |-
    huge_pages = off
    listen_addresses = '*'
```
Now for the helm values, we are probably mounting it a bit too often, but at least we need *both* at least one mount *and* the `postgresqlExtendedConf` value:
```
  postgresql:
    postgresqlDatabase: "describo"
    postgresqlUsername: "username"
    postgresqlPassword: "we should really use a secret here and document it"
    volumePermissions:
      enabled: true
    persistence:
      enabled: true
    image:
      debug: True
    postgresqlExtendedConf:
      huge_pages: "off"
    primary:
      extraVolumeMounts:
        - name: pg-sample-config
          mountPath: /opt/bitnami/postgresql/share/postgresql.conf.sample
          subPath: postgresql.conf.sample
        - name: pg-sample-config
          mountPath: /usr/share/postgresql/11.14/postgresql.conf.sample
          subPath: postgresql.conf.sample
        - name: pg-sample-config
          mountPath: /usr/share/postgresql/postgresql.conf.sample
          subPath: postgresql.conf.sample
      extraVolumes:
        - configMap:
            name: pg-sample-config
          name: pg-sample-config
```
