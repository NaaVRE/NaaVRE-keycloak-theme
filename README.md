# NaaVRE Keycloak theme

NaaVRE theme for Keycloak.

## Building

```shell
(cd src && zip -r ../naavre-keycloak-theme.jar .)
```

## Installation

Place `naavre-keycloak-theme.jar` in the `providers/` directory of Keycloak ([documentation](https://www.keycloak.org/ui-customization/themes#_deploying_themes)).

For instance, when running the official Keycloak image, the archive should be placed in `/opt/keycloak/providers/`:

```shell
docker run -v ./naavre-keycloak-theme.jar:/opt/keycloak/providers/naavre-keycloak-theme.jar ... quay.io/keycloak/keycloak:26.4.2 ...
```
