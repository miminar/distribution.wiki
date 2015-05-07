PR 344 analysis
===============
URL: https://github.com/docker/distribution/pull/344/files

**NOTE** that everything in this document is a subject to change.

Features
--------
### 1.7.0
- Block pull from/push to particular scope
- Block pull from/push to particular endpoint
- Block pull from/push to all scopes but specified
- Confirm pull from/push to scope
- Confirm pull from/push to endpoint
- Confirm pull from/push to all scopes but specified
- Specify the URL to a search index for the namespace
  - What does this mean?
- Create aliases for namespaces

### 1.8.0+
- Change the default namespace for all commands
- Search multiple registries at once
- Pull iterates over a list of configured namespaces in an attempt to resolve a short name
- Give Docker client some nice interface to configure namespaces

Name resolution for pull op
---------------------------
Straw man high-level algorithm for resolution of repository path to endpoints for pull command.

    func ResolveName(path) (name string, endpoints Endpoints, err error)
        // checks the first path element if the name contains at least one slash
        if looksLikeAlias(path) {
            // consult configuration file
            name = resolveAliasToNamespace(path)
        }
        if name == "" && !isFullyQualified(path) {
            // hardcoded in 1.7.0; later consult configuration file
            name = filepath.Join(getDefaultScope(), path)
        } else {
            name = path
        }
      
        /* Consult configuration file.
         * Block also if the namespace is a child of blocked one. */
        if isNamespaceBlocked(name, "pull") {
            err = errNamespaceBlocked(name, "pull")
            return
        }
        // consult configuration file
        if namespaceNeedsConfirmation(name, "pull") {
            if !askForConfirmation(name, "pull") {
                err = errOperationCancelled("pull")
                return
            }
        }
        /* If the namespace is configured, consult configuration file.
         * Otherwise use discovery on the namespace.
         * They will be sorted by priority. */
        endpoints := getRemoteEndpoints(name, "pull")
        // Consult configuration file. It should be handled by the above function. */
        endpoints = filterBlockedEndpoints(endpoints, "pull")
        if len(endpoints) {
            err = errNoEndpointsFound()
        }
        return
    }

Proposed namespace configuration amendments
-------------------------------------------
### To block pull/push from/to scope

     # Blocks pushes to `foo.bar/img/` and any sub-namespace.
     foo.bar/img/       push-block
     # Blocks pulls from `some.company/` and any sub-namespace.
     some.company/      pull-block

### To confirm pull/push from/to scope

     # Confirm pushes to `foo.bar/img/` and any sub-namespace.
     foo.bar/img/       push-confirm
     # Confirm pulls from `some.company/` and any sub-namespace.
     some.company/      pull-confirm

### To block pull/push from/to endpoint

    # Blocks pushes to `https://registry.company.ltd` endpoint
    *                   push        https://registry.company.ltd    block
    # Blocks pulls from `https://registry.company.ltd` endpoint
    *                   push        https://foo.bar                 block

### To make an alias

    foo.bar/img          alias      fb

Proposed amendments to namespaces utility
-----------------------------------------
### To block pull/push from/to scope/endpoint

    # If `pull|push` action is omitted, both actions will be blocked.
    # Endpoint has a schema (https?://).
    $ namespaces block [(push|pull)] <scope-or-endpoint>...

### To confirm pull/push from/to scope/endpoint

    # If `pull|push` action is omitted, both actions will require confirmation.
    # Endpoint has a schema (https?://).
    $ namespaces confirm (push|pull) <scope-or-endpoint>...

### To make an alias for a scope

    $ namespaces alias <scope> <alias>...

Proposed changes to Docker daemon's interface
---------------------------------------------
### Block access to namespaces not configured 

    $ docker -d --disable-pull-discovery=true --disable-push-discovery=true

### Confirm access to namespaces not configured

    $ docker -d --confirm-pull=true --confirm-push=true

Questions
---------
1. Does it make sense to block particular namespace, namespace scope with all descendants or particular endpoint?
2. What if distribution endpoint updates configuration of some namespace? How is it propagated to client having that namespace in its configuration file?
3. What does *Be able to specify the URL to a search index for the namespace* mean?
4. Does `local/<short-name>` denote a local image? Where is it recognized? In configuration file only? By docker client (e.g.: `docker inspect local/my/image`)?
5. Shall aliases and blocks be part of `.namespace.cfg` file?
   - IMHO they fit in quite good.
6. What are valid aliases?
   - `\w+(-\w+)*` ?
7. How to deal with short names? Won't the resolution of `<alias>/<short-name>` to `<namespace>/<short-name>` cause name clashes? Consider:

     1. having local Docker image `miminar/fedora`
     2. adding `127.0.0.1:5000/ alias miminar` to config
     3. `docker run miminar/fedora`  # does it refer or to local image to `127.0.0.1:5000/fedora`

   IMHO the image lookup should first try an exact name match. And if not found, try to expand alias and then do the discovery with default scope.
   
8. What about future enhancements of configuration format? Shall we ignore unrecognized actions, flags, etc.? Or shall we fail to parse such a file?
9. Does the order of entries in configuration file matter?
10. Can a *short name* contain more than one slash?
    - If I get [#303](https://github.com/docker/distribution/pull/303/files) right, it can.