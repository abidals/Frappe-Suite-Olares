# syntax=docker/dockerfile:1

ARG ERPNEXT_VERSION=v16.64.0
ARG HRMS_VERSION=v16.61.0
ARG CRM_VERSION=v16.10.0
ARG HELPDESK_VERSION=v16.3.0
ARG TELEPHONY_COMMIT=ce3eed5283b4145c4d9fd9e79f3fc24aff0a5896
ARG WIKI_COMMIT=v3.7.0
ARG INSIGHTS_COMMIT=v3.52.1

# Build the architecture-independent Frappe app assets natively on the build
# host. This avoids running esbuild under QEMU when the target differs from
# the build platform.
FROM --platform=$BUILDPLATFORM frappe/erpnext:${ERPNEXT_VERSION} AS assets

ARG HRMS_VERSION
ARG CRM_VERSION
ARG HELPDESK_VERSION
ARG TELEPHONY_COMMIT
ARG WIKI_COMMIT
ARG INSIGHTS_COMMIT

USER frappe
WORKDIR /home/frappe/frappe-bench
ENV PATH=/home/frappe/.nvm/current/bin:${PATH}
ENV BENCH_DISABLE_UV=1

RUN bench get-app --skip-assets --branch "${HRMS_VERSION}" https://github.com/frappe/hrms.git \
 && bench get-app --skip-assets --branch develop https://github.com/frappe/telephony.git \
 && git -C apps/telephony checkout "${TELEPHONY_COMMIT}" \
 && bench get-app --skip-assets --branch "${CRM_VERSION}" https://github.com/frappe/crm.git \
 && bench get-app --skip-assets --branch "${HELPDESK_VERSION}" https://github.com/frappe/helpdesk.git \
 && bench get-app --skip-assets --branch "${WIKI_COMMIT}" https://github.com/frappe/wiki.git \
 && bench get-app --skip-assets --branch "${INSIGHTS_COMMIT}" https://github.com/frappe/insights.git

# Studio's Vite build imports socketio_port from the bench config.
RUN printf '{"socketio_port": 9000}\n' > sites/common_site_config.json

RUN rm -rf sites/assets \
 && bench build --apps "hrms,telephony,crm,helpdesk,wiki,insights" \
 && python3 - <<'PY'
import json
import os

CUSTOM_APPS = ("hrms", "telephony", "crm", "helpdesk", "wiki", "insights")
built = "/home/frappe/frappe-bench/sites/assets"
out = "/home/frappe/frappe-bench/custom-assets"
os.makedirs(out, exist_ok=True)

for name in ("assets.json", "assets-rtl.json"):
    src = os.path.join(built, name)
    entries = json.load(open(src)) if os.path.exists(src) else {}
    filtered = {
        key: value
        for key, value in entries.items()
        if any(
            key.startswith(f"{app}.") or value.startswith(f"/assets/{app}/")
            for app in CUSTOM_APPS
        )
    }
    with open(os.path.join(out, name), "w") as f:
        json.dump(filtered, f, indent=1)
    print(f"{name}: kept {len(filtered)} custom app asset entries")
PY

# Install the apps for the target platform and graft in the prebuilt assets.
FROM frappe/erpnext:${ERPNEXT_VERSION}

ARG HRMS_VERSION
ARG CRM_VERSION
ARG HELPDESK_VERSION
ARG TELEPHONY_COMMIT
ARG WIKI_COMMIT
ARG INSIGHTS_COMMIT

# The stock template hardcodes the Origin header to the internal site name,
# which the realtime service rejects when the app is served from a public
# Olares hostname. Use the incoming forwarded scheme and Host instead.
USER root
RUN sed -i 's|proxy_set_header Origin .*|proxy_set_header Origin $proxy_x_forwarded_proto://$host;|' /templates/nginx/frappe.conf.template

USER frappe
WORKDIR /home/frappe/frappe-bench
ENV PATH=/home/frappe/.nvm/current/bin:${PATH}
ENV BENCH_DISABLE_UV=1

RUN bench get-app --skip-assets --branch "${HRMS_VERSION}" https://github.com/frappe/hrms.git \
 && bench get-app --skip-assets --branch develop https://github.com/frappe/telephony.git \
 && git -C apps/telephony checkout "${TELEPHONY_COMMIT}" \
 && bench get-app --skip-assets --branch "${CRM_VERSION}" https://github.com/frappe/crm.git \
 && bench get-app --skip-assets --branch "${HELPDESK_VERSION}" https://github.com/frappe/helpdesk.git \
 && bench get-app --skip-assets --branch "${WIKI_COMMIT}" https://github.com/frappe/wiki.git \
 && bench get-app --skip-assets --branch "${INSIGHTS_COMMIT}" https://github.com/frappe/insights.git

# Copy only the built assets and generated pages from the assets stage. The
# target base image keeps its own frappe/erpnext assets, whose hashes differ
# between amd64 and arm64.
COPY --from=assets /home/frappe/frappe-bench/apps/hrms/hrms/public/ /home/frappe/frappe-bench/apps/hrms/hrms/public/
COPY --from=assets /home/frappe/frappe-bench/apps/hrms/hrms/www/ /home/frappe/frappe-bench/apps/hrms/hrms/www/
COPY --from=assets /home/frappe/frappe-bench/apps/telephony/telephony/public/ /home/frappe/frappe-bench/apps/telephony/telephony/public/
COPY --from=assets /home/frappe/frappe-bench/apps/crm/crm/public/ /home/frappe/frappe-bench/apps/crm/crm/public/
COPY --from=assets /home/frappe/frappe-bench/apps/crm/crm/www/ /home/frappe/frappe-bench/apps/crm/crm/www/
COPY --from=assets /home/frappe/frappe-bench/apps/helpdesk/helpdesk/public/ /home/frappe/frappe-bench/apps/helpdesk/helpdesk/public/
COPY --from=assets /home/frappe/frappe-bench/apps/helpdesk/helpdesk/www/ /home/frappe/frappe-bench/apps/helpdesk/helpdesk/www/
COPY --from=assets /home/frappe/frappe-bench/apps/wiki/wiki/public/ /home/frappe/frappe-bench/apps/wiki/wiki/public/
COPY --from=assets /home/frappe/frappe-bench/apps/wiki/wiki/www/ /home/frappe/frappe-bench/apps/wiki/wiki/www/
COPY --from=assets /home/frappe/frappe-bench/apps/insights/insights/public/ /home/frappe/frappe-bench/apps/insights/insights/public/
COPY --from=assets /home/frappe/frappe-bench/apps/insights/insights/www/ /home/frappe/frappe-bench/apps/insights/insights/www/
COPY --from=assets /home/frappe/frappe-bench/apps/frappe/frappe/public/dist/page-island/ /home/frappe/frappe-bench/apps/frappe/frappe/public/dist/page-island/
COPY --from=assets /home/frappe/frappe-bench/custom-assets/assets.json /tmp/custom-assets.json
COPY --from=assets /home/frappe/frappe-bench/custom-assets/assets-rtl.json /tmp/custom-assets-rtl.json
COPY hub/hub.py /home/frappe/frappe-bench/apps/hrms/hrms/www/hub.py
COPY hub/hub.html /home/frappe/frappe-bench/apps/hrms/hrms/www/hub.html

RUN for app in hrms telephony crm helpdesk wiki insights; do \
      ln -s "/home/frappe/frappe-bench/apps/${app}/${app}/public" "/home/frappe/frappe-bench/assets/${app}"; \
    done \
 && python3 - <<'PY'
import json
import os

assets = "/home/frappe/frappe-bench/assets"
for name, src in (
    ("assets.json", "/tmp/custom-assets.json"),
    ("assets-rtl.json", "/tmp/custom-assets-rtl.json"),
):
    path = os.path.join(assets, name)
    with open(path) as f:
        merged = json.load(f)
    with open(src) as f:
        merged.update(json.load(f))
    with open(path, "w") as f:
        json.dump(merged, f, indent=1)
PY
