`./pillar/` contains sample sls and a top file for your perusal. This section delves into more detail about the values you may find or need in the pillar sls files you generate.

Values currently in use:

## Backend ##
### Django ###
- `project_name`: What the containing directory, logs, etc. will be namespaced under when deployed.
- `django_project_name`: Name of the project's root directory and wsgi namespace.
- `python_bin`: System path on deployed servers to the python binary we want the project to use.
- `pip bin`: System path on deployed servers to the pip binary we want the project to use.
- `split_ends`: Boolean value indicating support for a django api + angular frontend project.
- `git_revision`: String value indicating the backend project branch to checkout.
- `git_upstream`: String value indicating the url/ssh location to checkout the backend project.
- `django_settings_module`: String in python module form (e.g. `project.settings.production`) indicating the settings to source to uwsgi/virtualenvs for the backend.
- `wsgi_module`: String indicating the wsgi namespace for uwsgi.
- `uwsgi_ini`: String indicating path relative to the backend project to find a custom uwsgi configuration file to call from our service.
- `fqdn`: String indicating the primary domain to support. Used by default nginx config, and Django settings via environment vars.
- `additional_domains`: List of strings indicating additional allowed domains for nginx, caddy, and/or Django.
- `project_envs`: Dictionary of environment vars to source into virtualenvs and uwsgi for runtime.

### Nginx / Caddy ###
- `nginx_conf`: String indicating path relative to the backend project to find a custom nginx configuration file to symlink to /etc/nginx/sites-enabled/.
- `redirect_domains`: List of strings indicating domains to automatically redirect to the FQDN via nginx or caddy.

### DB / PSQL ###
- `postgres_version`: String indicating which version of postgres to install.
- `db_user`: String indicating what Django should use to connect to the database at runtime / to provision postgres if we're installing it.
- `db_pass`: String indicating what Django should use to connect to the database at runtime / to provision postgres if we're installing it.
- `db_name`: String indicating what Django should use to connect to the database at runtime / to provision postgres if we're installing it.
- `db_host`: String indicating what Django should use to connect to the database at runtime / to provision postgres if we're installing it.

### LetsEncrypt ###
```yaml
letsencrypt:
  config: |
    server = https://acme-v01.api.letsencrypt.org/directory
    email = kcole@izeni.com
    authenticator = webroot
    webroot-path = /opt/webroot/
    agree-tos = True
    renew-by-default = True
  domainsets:
    www:
      - izeni.com
      - www.izeni.com
```
* `letsencrypt`: Dictionary containing config & domainsets.
* `config`: Dictionary containing LE global settings.
* `server`: Which server to negotiate keys with.
* `email`: On-file email in case of expiration or support notices
* `authenticator`: Method for LE to verify ownership. Typically `webroot`.
* `webroot-path`: Directory for LE to put challenges to be served by our webserver. Typically `/opt/webroot/`.
* `agree-tos`: Bool to avoid interactive LE.
* `renew-by-default`: Bool to indicate LE bot behavior. Renew vs regenerate.
* `domainsets`: dictonary containing www
* `www`: list containing strings of domains to add to our certificate. First one should be the FQDN.

## Frontend ##
- `frontend_git_revision`: String value indicating the frontend project branch to checkout.
- `frontend_git_upstream`: String value indicating the url/ssh location to checkout the frontend project.
- `frontend_env`: String value indicating the NODE_ENV to be set for our build tools.
- `webpack`: Bool indicating gulp vs webpack project.
- `frontend_only`: Bool indicating no api backend.