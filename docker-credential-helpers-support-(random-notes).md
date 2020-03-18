Started to look around how to introduce credHelpers support in docker-machine, but did not get far.

```
https://github.com/awslabs/amazon-ecr-credential-helper
https://docs.docker.com/engine/reference/commandline/login/ (credHelpers)
```

```
diff --git a/libmachine/mcndockerclient/docker_client.go b/libmachine/mcndockerclient/docker_client.go
index 828dc76..523767a 100644
--- a/libmachine/mcndockerclient/docker_client.go
+++ b/libmachine/mcndockerclient/docker_client.go
@@ -29,11 +29,34 @@ func CreateContainer(dockerHost DockerHost, config *dockerclient.ContainerConfig
                return err
        }
 
+        serverAddress
+        creds, err := client.Get(c.programFunc, serverAddress)
+       if err != nil {
+               if credentials.IsErrCredentialsNotFound(err) {
+                       // do not return an error if the credentials are not
+                       // in the keychain. Let docker ask for new credentials.
+                       return ret, nil
+               }
+               return ret, err
+       }
+       var authConfig *dockerclient.AuthConfig
+        authConfig.Username, Passoword, RegistryToken
+        authConfig := &dockerclient.AuthConfig{
+               Username: creds.Username,
+                Password: creds.Secret,
+                RegistryToken: ""
+        }
+        cliAuthConfig := docker.cli.config.file.getAuthConfig(registryHostname)
+        authConfig := &dockerclient.AuthConfig{
+               Username: cliAuthConfig.Username,
+                Password: cliAuthConfig.Secret,
+                RegistryToken: cliAuthConfig.IdentityToken
+        }
+
        if err = docker.PullImage(config.Image, nil); err != nil {
                return fmt.Errorf("Unable to pull image: %s", err)
        }
 
-       var authConfig *dockerclient.AuthConfig
        containerID, err := docker.CreateContainer(config, name, authConfig)
        if err != nil {
                return fmt.Errorf("Error while creating container: %s", err)

```