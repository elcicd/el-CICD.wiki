# 2.0 Proposed

* Pluggable template engine
    * OKD to Groovy templates
    * Centralized Helm template support
* OKD BuildConfigs to CasC and Jobs DSL
    * CRD with cron seed job?
* Federated deployment approach
    * Follow example from image repo per env
    * prod regions must match clusters now, too
* Support Blue/Green and Canary deployments
    * Use Istio?
* Integration testing per non-prod env support
* elcicd.sh to kubectl plugin [DONE]
* move all oc refs to kubectl
    * set oc or kubectl as binary in conf files
* .openshift folder to .elcicd
    * warn users .openshift folder is deprecated
* auto-generate dev and tutorial environment [95% DONE]
* Remove s2i image builds
    * Replace with direct, non-root podman calls (unshare)
* Add hook for image scans in image builds before pushing
* Add hook at end of deployment for integration/smoke testing

