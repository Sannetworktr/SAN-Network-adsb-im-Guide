## Simplified station setup · 5 December 2026

1. Open https://www.sannetwork.net/connect/adsb?lang=en and select your existing setup. No extra container is needed for an existing decoder.
2. In Member → Stations → Add station, name the receiver, select ADS-B and create its sending connection with the Data Supply Declaration. Copy the station-specific connector. Keep existing connections and UUIDs; do not rotate them for this guide.
3. Append the SAN connector without replacing other destinations. After real positions are accepted, refresh Stations, claim the station and save antenna location and equipment. A socket connection alone does not confirm accepted positions.

MLAT is optional after claiming ADS-B: https://www.sannetwork.net/connect/mlat?lang=en . Use the same station’s ADS-B sending key and accurate antenna latitude, longitude and height above mean sea level. Connected / waiting for peers is different from synchronized. Never send MLAT results back as raw receiver input.

AIS, VHF, VDL2/ACARS, ACARS, HFDL and SATCOM have separate guided connections at https://www.sannetwork.net/connect . Each receiver and data type keeps its own connection. Existing feeds remain configured.

