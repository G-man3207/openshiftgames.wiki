# EX280 Prep mode

The in-app study dashboard for **EX280V422**: every official objective bullet, tracked against the
game content that practises it.

Open it from the main menu (**EX280 Prep**), from the in-game toolbar, with the `?` key, or directly at
<https://shifting.pro/?panel=exam>.

The tracker knows **9 objective groups / 55 official bullets** and turns them into a single readiness
verdict. Everything is stored in your browser, so progress survives a reload.

## What's in it

| Tab | Contents |
|---|---|
| **Objective tracker** | Every official bullet in Red Hat's nine groups: mastery status, a plain-language summary, the real `oc` commands with copy buttons, the Red Hat docs link, and the campaign level / timed lab / quick lab that drills it. |
| **Quick labs** | Nine do-it-now drills. Each shows the steps, the commands and hints, launches Sandbox mode, and can be marked complete. |
| **Cheat sheet** | 109 verified `oc` commands in 10 searchable groups, each with a copy button and a docs link. |
| **Exam facts** | EX280V422 identity, format, the persistence rule, recommended preparation, official links, and the scoring/validity caveat. |

## How mastery works

A bullet is **Mastered** when any of these are true:

- a linked campaign level is completed,
- a linked timed lab is completed, or
- you mark the linked quick lab complete.

A bullet counts as **practiced** once you have started one of its drills.

The readiness badge is honest about what it knows: **Exam ready at ≥ 90% of the 55 bullets mastered**,
60–89% shows "Almost there", below that "Keep going". Passing score, score scale and certification
validity are not published by Red Hat on the exam page; the Exam facts tab links the Certification
Program Guide and says so.

## Quick labs

| Lab | Commands |
|---|---|
| **Projects & the oc CLI** | `oc new-project ex280-lab --display-name="EX280 Lab"`<br>`oc new-app --image=registry.redhat.io/ubi9/ubi-minimal --name=lab-app`<br>`oc get pods`<br>`oc delete project ex280-lab` |
| **HTPasswd users & login** | `htpasswd -c -B -b users.htpasswd ex280-user 'Passw0rd!'`<br>`oc create secret generic htpass-secret --from-file=htpasswd=users.htpasswd -n openshift-config`<br>`oc apply -f oauth.yaml`<br>`oc login -u ex280-user` |
| **Route with edge TLS** | `oc new-project web`<br>`oc create secret tls web-tls --cert=tls.crt --key=tls.key`<br>`oc create route edge web --service=web --hostname=web.apps.example.com --cert=tls.crt --key=tls.key`<br>`oc get route web -o yaml` |
| **BuildConfig → Build → ImageStream** | `oc new-project build-lab`<br>`oc new-app https://github.com/sclorg/nodejs-ex.git --name=app`<br>`oc logs -f bc/app`<br>`oc get is app -o yaml` |
| **Kustomize prod overlay** | `oc kustomize kustomize/overlays/prod`<br>`oc apply -k kustomize/overlays/prod`<br>`oc get deployment -n prod` |
| **ResourceQuota + LimitRange** | `oc new-project quota-lab`<br>`oc create quota compute-quota --hard=pods=4,requests.cpu=1,requests.memory=1Gi --namespace=quota-lab`<br>`oc create -f limitrange.yaml -n quota-lab`<br>`oc get quota,limits -n quota-lab` |
| **Service account + SCC grant** | `oc new-project scc-lab`<br>`oc create sa robot -n scc-lab`<br>`oc adm policy add-scc-to-user anyuid -z robot -n scc-lab`<br>`oc get pod <pod> -o jsonpath='{.metadata.annotations.openshift\.io/scc}'` |
| **Install an operator** | `oc new-project operators-lab`<br>`oc apply -f operatorgroup.yaml`<br>`oc get packagemanifests -n openshift-marketplace`<br>`oc apply -f subscription.yaml`<br>`oc get sub,csv,installplan -n operators-lab` |
| **Job + CronJob** | `oc new-project jobs-lab`<br>`oc create job pi --image=perl -- perl -Mbignum=bpi -wle 'print bpi(2000)'`<br>`oc get jobs`<br>`oc create cronjob pi --image=perl --schedule='*/1 * * * *' -- perl -Mbignum=bpi -wle 'print bpi(2000)'` |

## Objective → game content

Each table maps the official bullets of one objective group to the campaign levels, timed labs and quick
labs in the game that practise it.

### Manage OpenShift Container Platform

Docs: <https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/html/cli_tools/index> · objectives: 14

| # | Objective | Campaign levels | Timed labs | Quick labs |
|---|---|---|---|---|
| 1 | **Use the web console to manage and configure an OpenShift cluster** | 1, 3, 20 | 12 | — |
| 2 | **Use the command-line interface to manage and configure an OpenShift cluster** | 1, 2, 4 | 12 | — |
| 3 | **Create and delete projects** | 1, 15 | 1, 12 | Projects & the oc CLI |
| 4 | **Locate and examine container images** | 9 | 5 | — |
| 5 | **Identify images using tags and digests** | 9 | 5 | — |
| 6 | **Query, format, and filter attributes of Kubernetes resources** | 2 | 12 | — |
| 7 | **Import, export, and configure Kubernetes resources** | 4 | 4, 12 | — |
| 8 | **Examine resources and cluster status** | 3, 20 | 2 | — |
| 9 | **Monitor cluster events and alerts** | 3 | 2 | — |
| 10 | **View logs** | 3 | 2, 5 | — |
| 11 | **Assess the health of an OpenShift cluster** | 3, 20 | 2 | — |
| 12 | **Troubleshoot common container, pod, and cluster events and alerts** | 3, 10 | 2, 9 | — |
| 13 | **Use product documentation** | 1, 20 | 12 | — |
| 14 | **Be prepared to perform all tasks of a Red Hat Certified Technologist in OpenShift** | 20 | 12 | — |

### Declarative Resource Management

Docs: <https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/html/building_applications/index> · objectives: 7

| # | Objective | Campaign levels | Timed labs | Quick labs |
|---|---|---|---|---|
| 1 | **Work with resource manifests** | 4 | 4, 12 | — |
| 2 | **Deploy applications from YAML resource manifests** | 4, 11 | 1, 12 | — |
| 3 | **Update application deployments** | 4, 10 | 10 | — |
| 4 | **Deploy applications using Kustomize** | 5 | 4 | Kustomize prod overlay |
| 5 | **Work with Kustomize overlays** | 6 | 4 | — |
| 6 | **Create and use secrets** | 7 | 3, 11 | — |
| 7 | **Create and use configuration maps** | 7 | 12 | — |

### Deploy applications

Docs: <https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/html/building_applications/index> · objectives: 6

| # | Objective | Campaign levels | Timed labs | Quick labs |
|---|---|---|---|---|
| 1 | **Deploy applications from templates and Helm charts** | 8 | 12 | — |
| 2 | **Manage application deployments** | 8, 10 | 5, 12 | — |
| 3 | **Work with replica sets** | 10 | 10 | — |
| 4 | **Work with labels and selectors** | 2, 11 | 1, 9 | — |
| 5 | **Configure services** | 11 | 1, 3 | — |
| 6 | **Expose applications to external access** | 11, 12 | 1, 3 | Route with edge TLS |

### Manage authentication and authorization

Docs: <https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/html/authentication_and_authorization/index> · objectives: 5

| # | Objective | Campaign levels | Timed labs | Quick labs |
|---|---|---|---|---|
| 1 | **Configure the HTPasswd identity provider for authentication** | 13 | 11 | HTPasswd users & login |
| 2 | **Create and delete users** | 13 | 11 | — |
| 3 | **Modify user passwords** | 13 | 11 | — |
| 4 | **Create and manage groups** | 14 | 7, 11 | — |
| 5 | **Modify user and group permissions** | 14, 16 | 7, 12 | — |

### Configure network security

Docs: <https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/html/network_security/index> · objectives: 6

| # | Objective | Campaign levels | Timed labs | Quick labs |
|---|---|---|---|---|
| 1 | **Configure networking components** | 11, 12 | 3 | — |
| 2 | **Troubleshoot software defined networking** | 3, 11 | 9 | — |
| 3 | **Create and edit external routes** | 11, 12 | 3, 10 | — |
| 4 | **Control cluster network ingress** | 20 | 9 | — |
| 5 | **Secure external and internal traffic using TLS certificates** | 11, 12 | 3, 8 | — |
| 6 | **Configure application network policies** | 20 | 9 | — |

### Expose non-HTTP/SNI Applications

Docs: <https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/html/ingress_and_load_balancing/index> · objectives: 2

| # | Objective | Campaign levels | Timed labs | Quick labs |
|---|---|---|---|---|
| 1 | **Configure a load balancer service** | 12 | 10 | — |
| 2 | **Configure external application access** | 12 | 10 | — |

### Enable developer self-service

Docs: <https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/html/scalability_and_performance/compute-resource-quotas> · objectives: 5

| # | Objective | Campaign levels | Timed labs | Quick labs |
|---|---|---|---|---|
| 1 | **Configure cluster resource quotas** | 15 | 6 | — |
| 2 | **Configure project quotas** | 15 | 6 | ResourceQuota + LimitRange |
| 3 | **Configure project resource requirements** | 15, 20 | 6 | — |
| 4 | **Configure project limit ranges** | 15 | 6 | ResourceQuota + LimitRange |
| 5 | **Configure project templates** | 15, 8 | 12 | — |

### Manage OpenShift operators

Docs: <https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/html/operators/index> · objectives: 3

| # | Objective | Campaign levels | Timed labs | Quick labs |
|---|---|---|---|---|
| 1 | **Install an operator** | 12, 18 | 10 | Install an operator |
| 2 | **Uninstall an operator** | 18 | 10 | — |
| 3 | **Delete an operator** | 18 | 10 | — |

### Configure application security

Docs: <https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/html/authentication_and_authorization/index> · objectives: 7

| # | Objective | Campaign levels | Timed labs | Quick labs |
|---|---|---|---|---|
| 1 | **Configure and manage service accounts** | 16 | 8, 12 | Service account + SCC grant |
| 2 | **Run privileged applications** | 17 | 8 | — |
| 3 | **Manage and apply permissions using security context constraints** | 17 | 8 | Service account + SCC grant |
| 4 | **Create and apply secrets to manage sensitive information** | 7, 17 | 3, 8 | — |
| 5 | **Configure application access to Kubernetes APIs** | 16 | 7, 12 | — |
| 6 | **Deploy jobs to perform one-time tasks** | 19 | 12 | Job + CronJob |
| 7 | **Configure Kubernetes cron jobs** | 19 | 12 | — |

## For developers

The tracker is implemented in [`js/modes/ExamPrepMode.js`](https://github.com/G-man3207/openshiftgames/blob/main/js/modes/ExamPrepMode.js) over the data
in [`js/data/EX280Objectives.js`](https://github.com/G-man3207/openshiftgames/blob/main/js/data/EX280Objectives.js). The research behind it
(objectives verbatim, command citations, dated sources) lives in
[`docs/research/`](https://github.com/G-man3207/openshiftgames/blob/main/docs/research).

---

_Exam identity and objectives last verified 2026-11-03 against the redhat.com exam page and the Red Hat
LMS objectives PDF; command syntax verified against the OpenShift 4.22 documentation. OpenShift Games is
an unofficial educational project, not affiliated with or endorsed by Red Hat. OpenShift and Red Hat are
trademarks of Red Hat, Inc._
