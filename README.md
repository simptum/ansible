# Ansible

This repo is currently work in progress, but will be/is used for my
homelab deployment.

## Host configs file structure

From my previous work experience, I got into a habit of mirroring a
Linux host's file structure in my config management repo. There are two
main reasons I do this:
1. This makes editing config files easy, since it feels like a Linux
   host.
2. Config files are easy to read since new/deleted lines are explicit
   instead of needing to read awkward sed/awk/yml modifications.

How do I do this? Well, it starts with a standardized file structure
where `roles/$ROLE/files/rootfs/` equates to a host's root directory
(`/`). You may see typical directories such as `etc/`, `home/`, or
`usr/` here. An example:

```
roles/$ROLE/files/rootfs/
├── etc
│   └── systemd
│       └── system
│           └── foobar.service
├── home
│   └── user
│       └── .ssh
│           └── authorized_keys
└── usr
    └── local
        └── bin
            └── bat.sh
```

### Copy files to the host (w/o handlers), no passwordless sudo

A single `ansible.posix.synchronize` task can't pass the sudo/become
password to the remote rsync process, so we split it into two tasks.

1. Stage the files to the host in a cached directory using rsync:

    ```
    - name: Stage all files
      become: false
      ansible.posix.synchronize:
        src: rootfs/
        dest: "{{ ansible_env.HOME }}/.cache/rootfs-stage/"
        archive: false
        links: true
        recursive: true
        checksum: true
        delete: true
    ```
2. Rsync the remote cache (local to the host) to the root directory:

    ```
    - name: Install rootfs
      become: true
      ansible.posix.synchronize:
        src: "{{ ansible_env.HOME }}/.cache/rootfs-stage/"
        dest: /
        archive: false
        recursive: true
        links: true
        checksum: true
        delete: false
      delegate_to: "{{ inventory_hostname }}"
    ```

A couple notes regarding this method:

- Explicitly set `delete: false` to disable deletion for both clarity
  and safety.
- You also need to ensure `ansible_env.HOME` resolves to the
  unprivileged user's home directory.
