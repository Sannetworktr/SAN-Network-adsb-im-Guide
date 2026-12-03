# SAN Network: adsb.im and Raspberry Pi

Add SAN Network to an existing adsb.im receiver without removing any current aggregator feeds.

## Existing adsb.im receiver

1. In adsb.im, save a backup under System -> Backup. Keep SDR assignments, gain and existing aggregators unchanged.
2. Sign in at https://www.sannetwork.net/member?lang=en#stations, choose Add station, enter a station name, select ADS-B and accept the Data Supply Declaration. Copy that station’s generated Ultrafeeder / Beast line. Each receiver needs a separate connection and UUID.
3. Open the local adsb.im interface. Go to Setup -> Expert -> Add additional Ultrafeeder arguments.
4. Append the complete personal SAN line after the existing entries. End each entry with a semicolon. Do not replace the receiver’s global UUID or any other network’s UUID. Example only:

```text
adsb,ingest.sannetwork.net,30004,beast_reduce_plus_out,uuid=YOUR_SAN_STATION_UUID;
```

5. Click Apply for this arguments field. Ultrafeeder may restart briefly. Check its logs and the SAN panel after valid aircraft positions arrive.
6. Select the newly received station in SAN and claim it with its name, location and equipment. Claimed stations appear on the station list, coverage and map.

No inbound router port is needed; the receiver connects outbound to ingest.sannetwork.net TCP 30004.

## New Raspberry Pi receiver

Use a supported Raspberry Pi, suitable power supply, microSD, 1090 MHz antenna, compatible SDR and Ethernet/Wi-Fi. Download the official adsb.im image for your exact board. Back up the card first: writing an image erases it. Boot the Pi, open its local setup page, enter the station name and antenna location/elevation, assign the ADS-B SDR and configure the networks you wish to feed. Then follow the existing-receiver steps above.

Do not overwrite a working SAN receiver merely to add this feed. The SAN Ankara Pi 5 uses Ubuntu with its existing FlightAware receiver and a separate RTL-SDR for VDL2; a fresh adsb.im image is an alternative for new receivers, not a required migration.

## Verification

Check a recent Last received time and accepted positions for the correct station. A connected socket without decoded positions is not sufficient. Do not run an old SAN HTTPS adapter and Beast connector with the same station key at once. Multiple physical locations require separate station connections under your account.

This line is ADS-B / Mode-S intake, not an MLAT server. Use the separate SAN MLAT guide for MLAT. Beast TCP is unencrypted; keep the station UUID private.

If no data arrives, check the copied UUID, key state, DNS/internet access and outbound TCP 30004, then inspect adsb.im Ultrafeeder logs. Do not expose the receiver management interface publicly.

## Rollback

Remove only the SAN line and Apply, or restore the saved adsb.im settings. Keep all other network feeds. You may revoke only this station’s SAN key if you wish to disconnect it.

Official adsb.im documentation: https://adsb.im/

Other Docker/readsb setups: https://github.com/Sannetworktr/SAN-Network-Ultrafeeder-Guide

SAN support: https://forum.sannetwork.net/

Updated 3 December 2026. The official Expert form/configuration and SAN ARM64 connector were checked; this is not a claim of testing a complete new SD-image installation.
