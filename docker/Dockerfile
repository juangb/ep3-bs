FROM php:8.3-apache
RUN apt-get update && apt-get install -y --no-install-recommends libicu-dev \
 && docker-php-ext-install -j"$(nproc)" intl pdo_mysql \
 && a2enmod rewrite && rm -rf /var/lib/apt/lists/*
# Match the host user so Apache can write to the bind-mounted project
ARG HOST_UID=1000
ARG HOST_GID=1000
RUN usermod -o -u "$HOST_UID" www-data && groupmod -o -g "$HOST_GID" www-data
COPY apache.conf /etc/apache2/sites-available/000-default.conf
