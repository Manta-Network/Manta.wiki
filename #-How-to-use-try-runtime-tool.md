

1. Most-useful resources:

https://github.com/substrate-developer-hub/substrate-developer-hub.github.io/blob/try-runtime-docs/docs/knowledgebase/advanced/try-runtime.md

https://www.crowdcast.io/e/substrate-seminar/register?session=41

2. Run a local test-net to scrape data from:

* Clone and build ``manta-pc`` project:

```shell
git clone -b manta-pc https://github.com/Manta-Network/Manta.git
cd Manta
cargo build --release features=manta-pc,try-runtime
```

Take note that we specify the ``try-runtime`` feature.

* Clone and build Polkadot project:

```shell
git clone -b release-v0.9.8 https://github.com/Parity/polkadot.git
cd polkadot
cargo build --release
```

* Use `manta-pc-launch` to run a manta mini-system. If you want to know more, see https://github.com/Manta-Network/manta-pc-launch.

```shell
yarn start config.json
```

3. Run the full command:
```
/target/release/manta-pc \
--chain manta-pc-local \
--block-at <block-hash> \
try-runtime \
on-runtime-upgrade \
live
```

Take note that you must provide a ``--chain`` argument 

Furthermore you need to provide a block hash from the test-net we launched in step 3. Unfortunately we can only scrape the node with default port 9944.

Currently providing a custom port errors out, and needs to be investigatged.

``on-runtime-upgrade`` will invoke all the hooks in our pallets and runtime.

``live`` means we are going to scrape a live test-net, as opposed to loading a saved file.

For more help run ``/target/release/manta-pc try-runtime --help``