Sync Repo Plan;

1. Implement sync script to systemd to run as a service (on the <master-node> only); to be able to recover from reboot.
2. Add ssh keys for the <syncuser> to ensure passwordless encryption between <master-node> and <slave-node>
3. Configure rsyncd daemon on the <slave-node> to be always actively ready to accept from the <master-node>
4. QA test to ensure everything is working as expected.