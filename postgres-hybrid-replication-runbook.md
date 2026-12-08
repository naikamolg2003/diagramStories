# Runbook: On-Prem PostgreSQL 18 Primary + Azure Standby (Windows)

Lab goal: Windows 10 primary (on-prem) streams to an Azure Windows VM standby. Simulate on-prem failure and promote the Azure replica.

## Architecture

```
┌──────────────────────────┐                     ┌──────────────────────────┐
│  ON-PREM (Windows 10)    │                     │  AZURE (Windows Server)  │
│                          │   Tailscale tunnel  │                          │
│  PostgreSQL 18 PRIMARY   │────────────────────>│  PostgreSQL 18 STANDBY   │
│  read / write            │   WAL streaming     │  read-only (hot standby) │
│  port 5432               │   (port 5432)       │  port 5432               │
└──────────────────────────┘                     └──────────────────────────┘
            │                                                │
            │  normal: app connects here                     │  failover: app connects here
            ▼                                                ▼
        ┌─────────────────────────────────────────────────────────┐
        │                      Application                        │
        └─────────────────────────────────────────────────────────┘
```

## Failover flow

```
┌───────────────┐    ┌────────────────┐    ┌──────────────────┐    ┌──────────────────┐
│ Primary fails │───>│ Run pg_promote │───>│ Standby becomes  │───>│ App repointed to │
│ (service stop)│    │ on Azure       │    │ read / write     │    │ Azure IP         │
└───────────────┘    └────────────────┘    └──────────────────┘    └──────────────────┘
```

## Variables (fill in)

| Item | Value |
|---|---|
| Primary Tailscale IP | `<PRIMARY_IP>` |
| Standby Tailscale IP | `<STANDBY_IP>` |
| Replication user | `replicator` |
| Replication password | `ChangeMe123` (lab only) |
| Data dir (both) | `C:\Program Files\PostgreSQL\18\data` |
| Service name | `postgresql-x64-18` |

---

## Phase 1: Azure VM (about 30 min)

1. Azure Portal > Create VM: Windows Server 2022, size B2s (or similar), any nearby region.
2. Allow RDP (3389) to connect. No Postgres port needed in the NSG, since traffic goes through Tailscale.
3. RDP in, install **PostgreSQL 18.x** (same major version as the PC). Use the same installer defaults.
4. Install **Tailscale**, sign in with the same account as your PC.
5. Note the VM's Tailscale IP (`100.x.x.x`) as `<STANDBY_IP>`.

## Phase 2: Tailscale on the PC (about 5 min)

1. Install Tailscale on Windows 10, sign in with the same account.
2. Note the PC's Tailscale IP as `<PRIMARY_IP>`.
3. Test from the PC (PowerShell): `ping <STANDBY_IP>`

## Phase 3: Configure the primary (on-prem) (about 10 min)

**3.1** Edit `C:\Program Files\PostgreSQL\18\data\postgresql.conf` (Notepad as Administrator):

```
listen_addresses = '*'
wal_level = replica
max_wal_senders = 10
hot_standby = on
```

**3.2** Append to `pg_hba.conf` in the same folder:

```
host replication replicator <STANDBY_IP>/32 scram-sha-256
```

**3.3** Create the replication role:

```
psql -U postgres -c "CREATE ROLE replicator WITH REPLICATION LOGIN PASSWORD 'ChangeMe123';"
```

**3.4** Open the firewall (Admin PowerShell):

```
New-NetFirewallRule -DisplayName "PG" -Direction Inbound -Protocol TCP -LocalPort 5432 -Action Allow
```

**3.5** Restart Postgres (Admin PowerShell):

```
Restart-Service postgresql-x64-18
```

**3.6** Optional test data:

```
psql -U postgres -c "CREATE TABLE lab_test(id serial primary key, note text); INSERT INTO lab_test(note) VALUES ('from primary');"
```

## Phase 4: Build the standby on Azure (about 15 min)

Run in **Admin PowerShell** on the Azure VM.

**4.1** Stop Postgres and empty the data directory:

```
Stop-Service postgresql-x64-18
Remove-Item "C:\Program Files\PostgreSQL\18\data\*" -Recurse -Force
```

**4.2** Take the base backup from the primary (`-R` creates `standby.signal` and the connection settings):

```
$env:PGPASSWORD = "ChangeMe123"
& "C:\Program Files\PostgreSQL\18\bin\pg_basebackup.exe" -h <PRIMARY_IP> -U replicator -D "C:\Program Files\PostgreSQL\18\data" -R -P -X stream
```

**4.3** Fix folder permissions (files were created by Administrator, but the service runs as Network Service):

```
icacls "C:\Program Files\PostgreSQL\18\data" /grant "NT AUTHORITY\NetworkService:(OI)(CI)F" /T
```

**4.4** Start the standby:

```
Start-Service postgresql-x64-18
```

If it fails to start, check the newest file in `C:\Program Files\PostgreSQL\18\data\log\`.

## Phase 5: Verify replication (about 5 min)

| Where | Command | Expected |
|---|---|---|
| Primary | `psql -U postgres -c "SELECT client_addr, state, sync_state FROM pg_stat_replication;"` | 1 row, state `streaming` |
| Standby | `psql -U postgres -c "SELECT pg_is_in_recovery();"` | `t` |
| Standby | `psql -U postgres -c "SELECT * FROM lab_test;"` | row from primary |
| Primary | `INSERT INTO lab_test(note) VALUES ('second row');` then re-query on standby | new row appears |
| Standby | `INSERT ...` | error: read-only transaction |

## Phase 6: Failover test (about 10 min)

**6.1** Simulate the outage on the on-prem PC:

```
Stop-Service postgresql-x64-18
```

**6.2** Promote the standby (on Azure):

```
psql -U postgres -c "SELECT pg_promote();"
```

**6.3** Verify:

```
psql -U postgres -c "SELECT pg_is_in_recovery();"
```

Expected: `f` (now a primary).

**6.4** Write test on Azure:

```
psql -U postgres -c "INSERT INTO lab_test(note) VALUES ('written after failover'); SELECT * FROM lab_test;"
```

**6.5** Point your app or `psql` to `<STANDBY_IP>`. This is the "route traffic through cloud" step.

## Phase 7: Failback (optional, learning)

The old primary has diverged and cannot simply rejoin. Rebuild it as a standby of Azure:

1. Stop Postgres on the PC and empty its data directory.
2. Run `pg_basebackup -h <STANDBY_IP> ... -R` on the PC (same as Phase 4).
3. Start it, then promote it and rebuild Azure as a standby if you want the original roles back.

## Phase 8: Cleanup (do today)

1. Azure Portal > Resource groups > delete the lab resource group (removes VM, disk, IP, NIC).
2. Remove the firewall rule on the PC:
   ```
   Remove-NetFirewallRule -DisplayName "PG"
   ```
3. Remove the `replicator` line from `pg_hba.conf` and drop the role if no longer needed.
4. Revert `listen_addresses` to `localhost` if you do not want network exposure.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `pg_basebackup` connection refused or timeout | Firewall, or Tailscale not connected | Check the firewall rule, `ping <PRIMARY_IP>` |
| `no pg_hba.conf entry for replication` | Wrong IP in `pg_hba.conf`, or not reloaded | Fix the IP, restart the primary |
| Password auth failed | Wrong role password | `ALTER ROLE replicator PASSWORD '...'` |
| Standby service will not start | Permissions on data dir | Re-run the `icacls` command in 4.3 |
| `pg_stat_replication` is empty | Standby not running, or `primary_conninfo` wrong | Check `postgresql.auto.conf` and the standby log |

## Notes

- The lab uses **asynchronous** replication, so a failover can lose the last few seconds of writes.
- Failover here is **manual**. Tools like Patroni or repmgr automate it (next learning step).
- Both sides must run the same major version (18.x) and the same OS family (Windows).
