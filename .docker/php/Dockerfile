FROM php:8.4-apache-trixie AS base
LABEL maintainer="AtroCore GmbH <support@atrocore.com>"

ARG SKELETON_VARIANT
ARG PRODUCTION_DOMAIN
ARG PRODUCTION_STABILITY
ARG PRODUCTION_DB
ARG TESTING_DOMAIN
ARG TESTING_STABILITY
ARG TESTING_DB
ARG DB_USER
ARG DB_PASSWORD

COPY --from=mlocati/php-extension-installer:2 /usr/bin/install-php-extensions /usr/local/bin/

RUN apt-get update \
    && apt-get upgrade -y \
    && apt-get install -y --no-install-recommends \
        git \
        cron \
        postgresql-client \
        zip unzip \
        locales \
        libldap-common \
    && install-php-extensions gd zip pdo_pgsql exif ftp ldap sockets xattr imagick \
    && rm /usr/local/bin/install-php-extensions \
    && rm -rf /var/lib/apt/lists/* /tmp/* \
    && mv "$PHP_INI_DIR/php.ini-production" "$PHP_INI_DIR/php.ini" \
    && printf "memory_limit = -1\nmax_execution_time = 0\nmax_input_time = -1\npost_max_size = 0\nupload_max_filesize = 0\nexpose_php = Off\n" >> "$PHP_INI_DIR/php.ini" \
    && sed -ri -e 's/^ServerTokens .*/ServerTokens Prod/' -e 's/^ServerSignature .*/ServerSignature Off/' /etc/apache2/conf-available/security.conf \
    && a2enmod rewrite && a2dissite 000-default

WORKDIR /var/www

COPY php/scripts /var/www/scripts

RUN chmod +x scripts/*.sh && mkdir -p /var/spool/cron/crontabs/ \
    && /bin/bash ./scripts/prepare-pim.sh --optional "${SKELETON_VARIANT}" "${TESTING_STABILITY}" "${TESTING_DOMAIN}" "${DB_USER}" "${DB_PASSWORD}" "${TESTING_DB}" \
    && /bin/bash ./scripts/prepare-pim.sh "${SKELETON_VARIANT}" "${PRODUCTION_STABILITY}" "${PRODUCTION_DOMAIN}" "${DB_USER}" "${DB_PASSWORD}" "${PRODUCTION_DB}" \
    && chown www-data:crontab /var/spool/cron/crontabs/www-data \
    && chmod 600 /var/spool/cron/crontabs/www-data \
    && rm -rf scripts && mkdir -p /var/www/.cache && chown www-data:www-data /var/www/.cache

COPY startup.sh /startup.sh
RUN chmod +x /startup.sh

CMD ["/startup.sh"]



FROM base AS pdf

RUN apt-get update && apt-get install -y --no-install-recommends \
        chromium \
        chromium-driver \
        libreoffice-core \
        libreoffice-writer \
        fonts-liberation \
    && rm -rf /var/lib/apt/lists/* \
    && ln -s /usr/bin/chromium /usr/bin/google-chrome