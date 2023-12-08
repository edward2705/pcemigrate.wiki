== Overview
The VEN migration tool was written to simplify the VEN migration process. 
The script was written in Powershell for Windows deployment and bash for Linux deployment.

=== Syntax
==== Linux Platform
  Usage: ./ven-migrate.sh --use_configfile --pce pce [ --port port ] --activation_code activation_code --migrate_type [ activate | pair] [ --api_version 
  API_VERSION ] [ --profile_id profile_id ] [ --vendir VEN directory ]
  Where:
    --use_configfile
      Use ven-migrate.conf configuration file
    --pce pce
    --port port, default: 443 [optional]
    --activation_code activation code
    --migrate_type activate | pair
      activate = deactivate and activate the ven
      pair = unpair and pair the ven
    --api_version API_VERSION, default: v25
    --profile_id profile_id
    --vendir VEN directory, default: /opt/illumio_ven

==== Windows Platform
  Usage: ven-migrate.ps1 -use_configfile -pce PCE [-port PORT] -activation_code ACTIVATION_CODE -migrate_type [activate|pair] [ -api_version
    API_VERSION ] [ -profile_id PROFILE_ID ] [ -vendir VEN_DIRECTORY ]
  Where:
    -use_configfile
     use ven-migrate.conf configuration file
    -pce PCE
    -port PCE Port, default: 443 [optional]
    -activation_code ACTIVATION_CODE
    -migrate_type [pair | activate]
    -api_version API_VERSION, default: v25 [required for migrate_type=pair ]
    -profile_id PROFILE_ID [required for migrate_type=pair ]
    -vendir VEN Directory, default: c:\Program Files\Illumio [optional]

There are two migration types:
 pair - unpair and pair the VEN
 activate - deactivate and activate the VEN


The script can either use the configuration file which defines the parameter needed or pass the parameter via CLI.

