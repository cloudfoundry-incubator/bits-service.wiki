The following is using a local blobstore

```
cd ~/workspace/bits-service-release
bosh create release --force
bosh upload release

./scripts/generate-test-bosh-lite-manifest templates/local.yml ../bits-service-ci/manifests/bits-release-network-local.yml
```

Remove all sections about blobstore jobs and cf release.

```
bosh deploy
```

Run a modified version of `add-route` where you've change the IP to 10.250.0.2
```
~/workspace/bosh-lite/bin/add-route
```

Run tests:
```
export BITS_SERVICE_ENDPOINT=10.250.0.2
bundle exec rake spec
``` 