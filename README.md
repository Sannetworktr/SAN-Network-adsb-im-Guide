# SAN Network adsb.im Guide

## Connect, verify and claim

1. Open [Feed Data](https://www.sannetwork.net/join?lang=en#data-feed) and choose the ADS-B card, or open [Stations](https://www.sannetwork.net/member?lang=en&service=adsb#stations) directly. Sign in to your SAN account.
2. Name the receiver, choose the applicable receiver or setup option, accept the Data Supply Declaration, and create the sending connection. Apply the generated setup on your receiver and keep your existing feed destinations. Create a separate connection for each receiver and data type.
3. After SAN accepts the first real upload for that connection, select **Claim this station**. Save the station country, coordinates, height above mean sea level, receiver and system. Repeat for each station you want to connect.
4. The Stations map opens at country scale and shows each claimed station as a red ring at its registered location. The map displays station centres, while aircraft, vessels and other observations are available in their respective views.


## Direct Ultrafeeder MLAT

Updated 7 December 2026.

1. Open [SAN Network MLAT setup](https://www.sannetwork.net/member?lang=en&service=mlat#guide) and sign in.
2. Select your claimed ADS-B station. Save accurate antenna latitude, longitude and height above mean sea level in metres. Each physical receiver needs its own connection.
3. Click **Copy MLAT line**. SAN inserts that station's registered ADS-B connection UUID automatically. This is the connection UUID, not the internal station ID. If no direct UUID exists, use the explicit create-connection button. Opening the page does not replace an existing UUID.
4. Append the copied line to your existing `ULTRAFEEDER_CONFIG`, retaining all other destinations and the global UUID. No extra SAN relay or container is needed for Ultrafeeder.

```text
mlat,ingest.sannetwork.net,31093,uuid=YOUR_SAN_UUID,--no-udp;
```

The matching ADS-B entry uses the same registered UUID:

```text
adsb,ingest.sannetwork.net,30004,beast_reduce_plus_out,uuid=YOUR_SAN_UUID;
```

For adsb.im, use Setup → Expert → Additional ultrafeeder parameters. For Docker Compose, validate the existing configuration with `docker compose config --quiet`, then recreate only the applicable Ultrafeeder service. Recreation may briefly interrupt that receiver; its other feeds reconnect. Never replace the entire configuration with these two examples.

Use only your own local raw, timestamped Beast receiver input. Never feed merged external data or returned MLAT results into this timing input. Ultrafeeder handles MLAT results through its existing MLAT hub. A local return port is optional and is omitted above to avoid collisions.

**Connected / waiting for peers** confirms a connection; it does not establish synchronization or a solved aircraft position. Solutions depend on suitable physical receivers with common coverage, timing and geometry. Disabled accounts, revoked or paused connections, ownership and IP restrictions remain enforced.

Direct TCP port 31093 is unencrypted. The registered UUID is an attribution identifier, not a cryptographic credential; keep connection lines private. The authenticated TLS relay remains an alternative for standalone clients. Port 31094 is a local relay port, not the public Ultrafeeder server.

[Current setup guide](https://www.sannetwork.net/connect/mlat?lang=en) · [Feed Data](https://www.sannetwork.net/join?lang=en#data-feed) · [Official Ultrafeeder documentation](https://github.com/sdr-enthusiasts/docker-adsb-ultrafeeder#mlat-configuration)
