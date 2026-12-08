ARG TENGINE_VERSION=3.2.0
ARG TONGSUO_VERSION=8.5.0

FROM debian:trixie-slim AS builder

ARG TENGINE_VERSION
ARG TONGSUO_VERSION

RUN set -eux \
    && apt-get update \
    && apt-get install --no-install-recommends --no-install-suggests -y \
        curl ca-certificates gcc libc6-dev make perl libpcre2-dev zlib1g-dev libzstd-dev  \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /usr/src

RUN set -eux \
    && curl -fsSL --retry 3 -o "tongsuo.tar.gz" https://github.com/Tongsuo-Project/Tongsuo/archive/refs/tags/$TONGSUO_VERSION.tar.gz && tar -zxf "tongsuo.tar.gz" \
    && curl -fsSL --retry 3 -o "tengine.tar.gz" https://github.com/alibaba/tengine/archive/refs/tags/$TENGINE_VERSION.tar.gz && tar -zxf "tengine.tar.gz"

WORKDIR /usr/src/tengine-${TENGINE_VERSION}

RUN set -eux \
    && dpkgArch="$(dpkg --print-architecture)" \
    && case "$dpkgArch" in \
         amd64|arm64) \
           tongsuo_opt="no-rc5 no-ssl3 no-ssl3-method enable-cms no-capieng no-rdrand no-shared no-tests enable-zlib enable-ec_nistp_64_gcc_128 enable-ec_sm2p_64_gcc_128 enable-ntls --api=1.1.1"; \
           ;; \
         armhf) \
           tongsuo_opt="linux-armv4 no-rc5 no-ssl3 no-ssl3-method enable-cms no-capieng no-rdrand no-shared no-tests enable-zlib enable-ntls --api=1.1.1"; \
           ;; \
         *) \
           echo "Unsupported architecture: $dpkgArch" >&2; \
           exit 1; \
           ;; \
       esac \
    && ./configure \
        --prefix=/etc/nginx \
        --sbin-path=/usr/sbin/nginx \
        --modules-path=/usr/lib/nginx/modules \
        --conf-path=/etc/nginx/nginx.conf \
        --error-log-path=/var/log/nginx/error.log \
        --http-log-path=/var/log/nginx/access.log \
        --pid-path=/run/nginx.pid \
        --lock-path=/run/nginx.lock \
        --http-client-body-temp-path=/var/lib/nginx/body \
        --http-proxy-temp-path=/var/lib/nginx/proxy \
        --http-fastcgi-temp-path=/var/lib/nginx/fastcgi \
        --http-uwsgi-temp-path=/var/lib/nginx/uwsgi \
        --http-scgi-temp-path=/var/lib/nginx/scgi \
        --user=nginx \
        --group=nginx \
        --with-compat \
        --with-file-aio \
        --with-threads \
        --with-http_addition_module \
        --with-http_auth_request_module \
        --with-http_dav_module \
        --with-http_flv_module \
        --with-http_gunzip_module \
        --with-http_gzip_static_module \
        --with-http_mp4_module \
        --with-http_random_index_module \
        --with-http_realip_module \
        --with-http_secure_link_module \
        --with-http_slice_module \
        --with-http_ssl_module \
        --with-http_stub_status_module \
        --with-http_sub_module \
        --with-http_v2_module \
        --with-mail \
        --with-mail_ssl_module \
        --with-stream \
        --with-stream_realip_module \
        --with-stream_ssl_module \
        --with-stream_ssl_preread_module \
        --with-pcre-jit \
        --with-stream_sni \
        --add-module=./modules/ngx_tongsuo_ntls \
        --add-module=./modules/ngx_http_upstream_check_module \
        --add-module=./modules/ngx_http_reqstat_module \
        --add-module=./modules/ngx_http_sysguard_module \
        --add-module=./modules/ngx_http_concat_module \
        --add-module=./modules/ngx_zstd \
        --with-openssl="/usr/src/Tongsuo-${TONGSUO_VERSION}" \
        --with-openssl-opt="$tongsuo_opt" \
    && make -j"$(nproc)" && make install DESTDIR=/out \
    && mkdir -p /out/usr/share/nginx && mv /out/etc/nginx/html /out/usr/share/nginx/

FROM debian:trixie-slim

ARG TENGINE_VERSION
ARG TONGSUO_VERSION

ENV NGINX_ENTRYPOINT_QUIET_LOGS=1

LABEL org.opencontainers.image.title="docker-tengine" \
      org.opencontainers.image.version="v${TENGINE_VERSION}-tongsuo.${TONGSUO_VERSION}" \
      org.opencontainers.image.authors="Dai Yeqi <daiyeqi@nichijou.com>" \
      org.opencontainers.image.source="https://github.com/daiyeqi/docker-tengine" \
      org.opencontainers.image.licenses="Apache-2.0"

RUN set -eux \
    && groupadd --system --gid 101 nginx \
    && useradd --system --gid nginx --no-create-home --home-dir /nonexistent --comment "nginx user" --shell /usr/sbin/nologin --uid 101 nginx \
    && apt-get update \
    && apt-get install --no-install-recommends --no-install-suggests -y \
        ca-certificates libpcre2-8-0 zlib1g libzstd1 gettext-base \
    && rm -rf /var/lib/apt/lists/*

COPY --from=builder /out/ /

COPY conf/nginx.conf /etc/nginx/nginx.conf
COPY conf/conf.d/default.conf /etc/nginx/conf.d/default.conf

COPY --chmod=755 docker-entrypoint/docker-entrypoint.sh /
COPY --chmod=755 docker-entrypoint/15-local-resolvers.envsh /docker-entrypoint.d/
COPY --chmod=755 docker-entrypoint/20-envsubst-on-templates.sh /docker-entrypoint.d/
COPY --chmod=755 docker-entrypoint/30-tune-worker-processes.sh /docker-entrypoint.d/

RUN set -eux \
    && mkdir -p /var/log/nginx /var/lib/nginx /run /usr/lib/nginx/modules && chown nginx:nginx /var/lib/nginx \
    && ln -sf /dev/stdout /var/log/nginx/access.log \
    && ln -sf /dev/stderr /var/log/nginx/error.log

ENTRYPOINT ["/docker-entrypoint.sh"]

EXPOSE 80

STOPSIGNAL SIGQUIT

CMD ["nginx", "-g", "daemon off;"]