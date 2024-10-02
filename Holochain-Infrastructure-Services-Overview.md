# Holochain Infrastructure Services Overview

> [!NOTE]
> this page is not exhaustive yet

## Overview

URI                                     | Configuration                                                                           | Users
----------------------------------------|-----------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
https://turn-0.infra.holochain.org      | [nixosConfigurations.turn-0][]                                                          | ?
https://bootstrap-0.infra.holochain.org | [nixosConfigurations.turn-0][]                                                          | &bull; [holochain/launcher's holochainManager][] <br>&bull; [moss's wdocker const] <br>&bull; [holo-nixpkgs' networks] <br>&bull; [holoom][]
https://signal-0.infra.holochain.org    | [nixosConfigurations.turn-0][]                                                          | &bull; [moss's cli][]
https://turn-1.infra.holochain.org      | [nixosConfigurations.turn-1][]                                                          | ?
https://bootstrap-1.infra.holochain.org | [nixosConfigurations.turn-1][]                                                          | &bull; [moss's wdocker const] <br>&bull; [holo-nixpkgs' networks]
https://signal-1.infra.holochain.org    | [nixosConfigurations.turn-1][]                                                          | &bull; [moss's cli][]
https://turn-2.infra.holochain.org      | [nixosConfigurations.turn-2][]                                                          | ?
https://bootstrap-2.infra.holochain.org | [nixosConfigurations.turn-2][]                                                          | &bull; [moss's wdocker const] <br>&bull; [holo-nixpkgs' networks] <br>&bull; [whos-in][]
https://signal-2.infra.holochain.org    | [nixosConfigurations.turn-2][]                                                          | &bull; [moss's cli][] <br>&bull; [whos-in][]
https://turn-3.infra.holochain.org      | [nixosConfigurations.turn-3][]                                                          | ?
https://bootstrap-3.infra.holochain.org | [nixosConfigurations.turn-3][]                                                          | ?
https://signal-3.infra.holochain.org    | [nixosConfigurations.turn-3][]                                                          | ?
wss://sbd-0.main.infra.holo.host        | [nixosConfigurations.sbd-0.main.infra.holo.host][]                                      | &bull; [holochain/launcher's holochainManager][] <br>&bull; [moss's wdocker const][] <br>&bull; [moss's cli][] <br>&bull; [holo-nixpkgs' networks][] <br>&bull; [tryorama's trycp][] <br>&bull; [holochain's conductor] <br>&bull; [holoom][] <br>&bull; [holochain-scalability-tests][]
stun:stun-0.main.infra.holo.host:443    | [nixosConfigurations.stun-0][]                                                          | &bull; [holochain/launcher's holochainManager][] <br>&bull; [kitsune_p2p's actor.rs][] <br>&bull; [moss's wdocker const][] <br>&bull; [holochain's conductor][] <br>&bull; [holo-nixpkgs' networks][] <br>&bull; [holoom][]
stun:stun-1.main.infra.holo.host:443    | [nixosConfigurations.stun-0][], currently not more than a duplicate DNS entry to stun-0 | see above
wss://sbd.holo.host                     | ?                                                                                       | &bull; [moss's cli][] <br>&bull; [moss's wdocker const][]
wss://signal.holo.host                  | ?                                                                                       | &bull; [moss's cli][]
https://devnet-bootstrap.holo.host      | ?                                                                                       | &bull; [tryorama's trycp][]

---

[nixosConfigurations.turn-0]: https://github.com/holochain/holochain-infra/tree/develop/modules/flake-parts/nixosConfigurations.turn-0
[nixosConfigurations.sbd-0.main.infra.holo.host]: https://github.com/holochain/holochain-infra/tree/develop/modules/flake-parts/nixosConfigurations.sbd-0.main.infra.holo.host
[nixosConfigurations.turn-1]: https://github.com/holochain/holochain-infra/tree/develop/modules/flake-parts/nixosConfigurations.turn-1
[nixosConfigurations.turn-2]: https://github.com/holochain/holochain-infra/tree/develop/modules/flake-parts/nixosConfigurations.turn-2
[nixosConfigurations.turn-3]: https://github.com/holochain/holochain-infra/tree/develop/modules/flake-parts/nixosConfigurations.turn-3
[nixosConfigurations.stun-0]: https://github.com/holochain/holochain-infra/tree/develop/modules/flake-parts/nixosConfigurations.stun-0.main.infra.holo.host

[holochain/launcher's holochainManager]: https://github.com/holochain/launcher/blob/e8714ace9ac5ef04e22c8b502bb38013570e5955/src/main/holochainManager.ts#L54

## sources

<details>
<summary><strong>github searches</strong>
</summary>

* [infra.holo.host](https://github.com/search?q=%22infra.holo.host%22+AND+NOT+%28repo%3Aholochain%2Fholochain-infra+OR+repo%3AHolo-Host%2Fhc-multiplexer%29&type=code)
* [infra.holochain.org](https://github.com/search?q=%22infra.holochain.org%22+AND+NOT+%28repo%3Aholochain%2Fholochain-infra+OR+repo%3AHolo-Host%2Fhc-multiplexer%29&type=code)

#### holochain

[holochain's conductor]: https://github.com/holochain/holochain/blob/a3b8c3196fccf6c20efc2aeade546c5687a9ea8c/crates/holochain_conductor_api/src/config/conductor.rs#L38

```rust
//!       signal_url: wss://sbd-0.main.infra.holo.host
//!
//!         "iceServers": [
//!           { "urls": ["stun:stun-0.main.infra.holo.host:443"] },
//!           { "urls": ["stun:stun-1.main.infra.holo.host:443"] }
```

#### holoom

[holoom]: https://github.com/holochain-open-dev/holoom/blob/4e28dcd9859879eb0c4e0e83c3101cf4d929a3c1/examples/emissions/agents/co2-sensor.ts#L20

```ts
   {
      bootstrapServerUrl: new URL("https://bootstrap-0.infra.holochain.org"),
      signalingServerUrl: new URL("wss://sbd-0.main.infra.holo.host"),
      iceServers: [
        "stun:stun-0.main.infra.holo.host:443",
        "stun:stun-1.main.infra.holo.host:443",
```

https://github.com/holochain-open-dev/holoom/blob/4e28dcd9859879eb0c4e0e83c3101cf4d929a3c1/examples/emissions/agents/token-mint-signer.ts#L32

```ts
      bootstrapServerUrl: new URL("https://bootstrap-0.infra.holochain.org"),
      signalingServerUrl: new URL("wss://sbd-0.main.infra.holo.host"),
      iceServers: [
        "stun:stun-0.main.infra.holo.host:443",
        "stun:stun-1.main.infra.holo.host:443",
```

#### tryorama

[tryorama's trycp]: https://github.com/holochain/tryorama/blob/3a687eb1fd1ab430793bbd9f6520b67b6aa0df00/ts/src/trycp/conductor/conductor.ts#L72

```ts
const HOLO_SIGNALING_SERVER = new URL("wss://sbd-0.main.infra.holo.host");
const HOLO_BOOTSTRAP_SERVER = new URL("https://devnet-bootstrap.holo.host");
```

#### holochain

[kitsune_p2p's actor.rs]: https://github.com/holochain/holochain/blob/a3b8c3196fccf6c20efc2aeade546c5687a9ea8c/crates/kitsune_p2p/kitsune_p2p/src/spawn/actor.rs#L31

```rust
const DEFAULT_WEBRTC_CONFIG: &str = r#"{
  "iceServers": [
    { "urls": ["stun:stun-0.main.infra.holo.host:443"] },
    { "urls": ["stun:stun-1.main.infra.holo.host:443"] }
  ]
}"#;
```

#### moss

[moss's wdocker const]: https://github.com/lightningrodlabs/moss/blob/ab0970a73162e5023e5087052d3a3d33a99bd83c/wdocker/src/const.ts#L22

```ts
export const PRODUCTION_SIGNALING_URLS = [
  'wss://sbd.holo.host',
  'wss://sbd-0.main.infra.holo.host',
```

```ts
export const PRODUCTION_BOOTSTRAP_URLS = [
  'https://bootstrap.holo.host',
  'https://bootstrap-2.infra.holochain.org',
  'https://bootstrap-1.infra.holochain.org',
  'https://bootstrap-0.infra.holochain.org',
];
```

[moss's cli]: https://github.com/lightningrodlabs/moss/blob/ab0970a73162e5023e5087052d3a3d33a99bd83c/src/main/cli/cli.ts#L24

```ts
export const PRODUCTION_SIGNALING_URLS = [
  'wss://sbd.holo.host',
  'wss://sbd-0.main.infra.holo.host',
```

```ts
export const PRODUCTION_BOOTSTRAP_URLS = [
  'https://bootstrap.holo.host',
  'https://bootstrap-2.infra.holochain.org',
  'https://bootstrap-1.infra.holochain.org',
  'https://bootstrap-0.infra.holochain.org',
];

// The first one will be picked by default. But all production signaling servers should be listed
// here since there is a check to prevent accidental use of a production signaling server in development
// mode
export const PRODUCTION_SIGNALING_URLS = [
  'wss://sbd.holo.host',
  'wss://sbd-0.main.infra.holo.host',
  'wss://signal-2.infra.holochain.org',
  'wss://signal-1.infra.holochain.org',
  'wss://signal-0.infra.holochain.org',
  'wss://signal.holo.host',
];
```

#### holo-nixpkgs

[holo-nixpkgs' networks]: https://github.com/Holo-Host/holo-nixpkgs/blob/03ee89f2e076f1f5efa165d1c3b1947b9bfb9e43/profiles/logical/holo-networks.nix#L13

```nix
  networkList = {
    devNet = {
        url = "https://devnet-router-registry.holo.host";
      };
      bootstrapUrl = "https://bootstrap-1.infra.holochain.org";
      proxy = rec {
        signalURL = "wss://sbd-0.main.infra.holo.host";
        # default that is also used by holochain
        webrtcConfig = {
          ice_servers = [
            { "urls" = [ "stun:stun-0.main.infra.holo.host:443" ]; }
            { "urls" = [ "stun:stun-1.main.infra.holo.host:443" ]; }
          ];
        };
      };
      chcUrl = "https://chc.dev.holotest.net";
    };

    qaNet = {
      bootstrapUrl = "https://bootstrap-1.infra.holochain.org";
      proxy = rec {
        signalURL = "wss://sbd-0.main.infra.holo.host";
        # default that is also used by holochain
        webrtcConfig = {
          ice_servers = [
            { "urls" = [ "stun:stun-0.main.infra.holo.host:443" ]; }
            { "urls" = [ "stun:stun-1.main.infra.holo.host:443" ]; }
          ];
        };
      };
      chcUrl = "https://chc.qa.holotest.net";
    };

    alphaNet = {
      bootstrapUrl = "https://bootstrap-0.infra.holochain.org";
      proxy = rec {
        signalURL = "wss://sbd-0.main.infra.holo.host";
        # default that is also used by holochain
        webrtcConfig = {
          ice_servers = [
            { "urls" = [ "stun:stun-0.main.infra.holo.host:443" ]; }
            { "urls" = [ "stun:stun-1.main.infra.holo.host:443" ]; }
          ];
        };
      };
      chcUrl = "https://chc.holo.host";
      };
    };

    mainNet = {
      bootstrapUrl = "https://bootstrap-0.infra.holochain.org";
      proxy = rec {
        signalURL = "wss://sbd-0.main.infra.holo.host";
        # default that is also used by holochain
        webrtcConfig = {
          ice_servers = [
            { "urls" = [ "stun:stun-0.main.infra.holo.host:443" ]; }
            { "urls" = [ "stun:stun-1.main.infra.holo.host:443" ]; }
          ];
        };
      };
      chcUrl = "https://chc.holo.host";

    scaleNet = {
      bootstrapUrl = "https://bootstrap-1.infra.holochain.org";
      proxy = rec {
        signalURL = "wss://sbd-0.main.infra.holo.host";
        # default that is also used by holochain
        webrtcConfig = {
          ice_servers = [
            { "urls" = [ "stun:stun-0.main.infra.holo.host:443" ]; }
            { "urls" = [ "stun:stun-1.main.infra.holo.host:443" ]; }
          ];
        };
      };
      chcUrl = "https://chc.scale.holotest.net";
    };
  };
```

#### holochain-scalability-tests

[holochain-scalability-tests]: https://github.com/Holo-Host/holochain-scalability-tests/blob/d07754c91c901fd469ea7c222788c1c74c4b30e4/tests/holofuel/src/handlers/HolofuelAgent.ts#L36

```ts
 async initialize() {
    let client = await this.scenario.addClient(this.server_url);
    client.signalingServerUrl = new URL("wss://sbd-0.main.infra.holo.host");
    let conductor = await client.addConductor();
    let ws = await conductor.adminWs();
    let key = await ws.generateAgentPubKey();
```


#### whos-in

[whos-in]: https://github.com/lightningrodlabs/whos-in

```json
i-port $UI_PORT network --bootstrap https://bootstrap-2.infra.holochain.org webrtc wss://signal-2.infra.holochain.org",
```

</details>
