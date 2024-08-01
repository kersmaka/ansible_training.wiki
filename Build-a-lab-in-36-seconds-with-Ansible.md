https://www.redhat.com/sysadmin/build-VM-fast-ansible

Connect to ansible parent:

```
C:\Users\admin>ssh root@ansible_parent
```

Grab a list of current running vm's:

```
root@ansibleparent:~# virsh list --all
```

Location of playbook that provisions a VM using the "kvm_provision" role located in "/home/mgearha1/ansible/kvmlab/roles/"

```
/home/mgearha1/ansible/kvmlab/kvm_provision.yaml
```

_**Note:** Roles let you automatically load related vars, files, tasks, handlers, and other Ansible artifacts based on a known file structure. After you group your content into roles, you can easily reuse them and share them with other users._

Defining each file the role uses to provision:

```
/home/mgearha1/ansible/kvmlab/roles/kvm_provision/defaults/main.yml
```

**defaults/main.yml:** Very low precedence values for variables provided by the role. A role’s own defaults will take priority over other role’s defaults, but any/all other variable sources will override this.

