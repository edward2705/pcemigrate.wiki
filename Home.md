# Overview

# Syntax
Usage: ./pcemigrate.sh -e|--export -i|--import -c|--create-umwl -d|--delete-umwl --from-pce <pce_name> --to-pce <pce_name>

`
  -e|--export             Export Illumio Objects (labels, labelgroups, service, rules, rulesets, workloads)
  -i|--import             Export Illumio Objects (labels, labelgroups, service, rules, rulesets, workloads)
  -c|--create-umwl        Create unmanaged workloads on existing managed workloads
  -d|--delete-umwl        Delete unmanaged workloads on existing managed workloads
  -s|--commit             Commit umwl changes [functionality to be added]
  -w|--workload           Workload
  -f|--from-pce pce_name  Source PCE
  -t|--to-pce pce_name    Target PCE
`