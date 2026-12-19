FROM chirpstack/chirpstack:4 AS chirpstack
COPY --chown=nobody:nogroup chirpstack/chirpstack.toml chirpstack/region_*.toml /etc/chirpstack/

FROM chirpstack/chirpstack-gateway-bridge:4 AS gateway-bridge
COPY --chown=nobody:nogroup chirpstack-gateway-bridge/chirpstack-gateway-bridge*.toml /etc/chirpstack-gateway-bridge/

FROM eclipse-mosquitto:2 AS mosquitto
COPY --chmod=0644 mosquitto/config/mosquitto.conf /mosquitto/config/mosquitto.conf

FROM postgres:14-alpine AS postgres
COPY --chmod=0755 postgresql/initdb/*.sh /docker-entrypoint-initdb.d/
