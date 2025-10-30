FROM debian:bookworm

# Install dependencies
RUN apt-get update && apt-get install -y \
	php \
	php-fpm \
	php-mysqli \
	mariadb-client \
	curl \
	&& rm -rf /var/lib/apt/lists/*

RUN curl -o /usr/local/bin/wp https://raw.githubusercontent.com/wp-cli/builds/gh-pages/phar/wp-cli.phar \ 
	&& chmod +x /usr/local/bin/wp

# PHP configuration
COPY ./conf/www.conf /etc/php/8.2/fpm/pool.d/www.conf

# WordPress installation
COPY ./conf/docker-entrypoint.sh /usr/local/bin/
RUN chmod +x /usr/local/bin/docker-entrypoint.sh

WORKDIR /var/www/html

ENTRYPOINT ["docker-entrypoint.sh"]

# Run in docker compose
CMD ["php-fpm8.2", "-F"]
