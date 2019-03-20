TODO: purpose/"mission statement"

# Scratchboard

* A distributed c++ compiler using openfaas.
* git plugin to use vault as signatory?


# Security

* Multipoint hardware separation including bootup images and subkeys on management device.  Tails bootup SD with ability only to certify and edit the master key and issue new certs.
* PXE bootup (more secure option?) cluster from management device.
* CURRENT IMAGES ARE NOT SECURE.

# Usability

* Default to massive paranoia and disable any other options until opened up in a way similar to running `fastboot oem unlock`.
* * Setup REQUIRES or STRONGLY ENCOURAGES printout of master key(s) and revocation certificates for main ID's of main system unseal keys.
* * REQUIRE user create a vault image (tails + vault + pgp access to master key) per master key created and burn on USB-SD or other bootable media.
* * REQUIRE all images (docker, etc...) be signed by, derived from, or certified by project key to contribute.  Every layer must be all the way to and including the root image.  NO SUCH KEY YET EXISTS.  Project owner's infrastructure is not up to properly securing such a key at this time.  Forks can of course have their own keys or none at all but such will be the requirement of any contributor.