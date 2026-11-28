# Kubernetes certification paths

This course builds the concepts and command-line habits needed for Kubernetes
certifications. The exams are practical or objective-based and their published
curricula change; always check the current official objectives before studying.

**Certification full names:**

- **KCNA** — Kubernetes and Cloud Native Associate
- **CKAD** — Certified Kubernetes Application Developer
- **CKA** — Certified Kubernetes Administrator
- **KCSA** — Kubernetes and Cloud Native Security Associate
- **CKS** — Certified Kubernetes Security Specialist

![Kubernetes certification paths](images/certification-path.svg)

## Choose a path

| Goal | Start with | Course lessons to revisit |
| --- | --- | --- |
| Broad cloud-native foundations | **KCNA** | 00-02, then all lessons |
| Build and operate applications | **CKAD** | 02-05, 07, 09-10 |
| Install and administer clusters | **CKA** | 01-02, 05-09 |
| Kubernetes security | **KCSA** for concepts; **CKS** for hands-on security | 08-09, then the official curriculum |

**CKS requires an active CKA certification.** KCNA and KCSA are useful
foundations, but are not prerequisites for CKA or CKAD.

## A practical preparation loop

1. Choose one certification and open its current curriculum below.
2. Turn every objective into a checklist. Mark it **know**, **can do**, or
   **need practice**.
3. For each hands-on objective, practice in a disposable cluster until you
   can complete it without copying a solution.
4. Repeat mixed tasks with a timer. Practice checking context, using
   `kubectl explain`, reading events, and verifying results.
5. Recheck the exam's Kubernetes version, allowed resources, format, and
   prerequisites before booking.

## Important gap to understand

This local kind course is a **foundation, not a promise that you are exam
ready**. It teaches core objects and workflows, but it does not yet provide
complete exam simulations. In particular:

- **CKA** also requires focused cluster-administration practice such as
  kubeadm installation and upgrades, node maintenance, and cluster
  troubleshooting.
- **CKAD** requires repeated timed application tasks, including creating and
  editing resources quickly.
- **CKS** needs substantial security practice beyond the security overview in
  this course, and an active CKA is required first.
- **KCNA/KCSA** include broader cloud-native concepts not covered in depth by
  this Kubernetes lab.

Use the course to build understanding, then close these gaps against the
specific exam's current syllabus.

## Official resources

- [CNCF certification overview](https://www.cncf.io/training/certification/)
- [KCNA](https://www.cncf.io/training/certification/kcna/)
- [KCSA](https://www.cncf.io/training/certification/kcsa/)
- [CKA exam](https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/)
- [CKAD exam](https://training.linuxfoundation.org/certification/certified-kubernetes-application-developer-ckad/)
- [CKS exam and prerequisite](https://training.linuxfoundation.org/certification/certified-kubernetes-security-specialist/)
- [CNCF's published certification curricula](https://github.com/cncf/curriculum)
