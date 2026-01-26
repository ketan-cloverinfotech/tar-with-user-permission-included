# tar-with-user-permission-included

## step 1: tar with all users permission included
```
SRC="/root/docker-compose/volumes"   # change if needed
OUT="/root/backups/volumes_$(date +%F_%H%M%S).tar"

mkdir -p "$(dirname "$OUT")"

# Create archive of everything under $SRC
tar -cpf "$OUT" \
  --acls \
  --xattrs --xattrs-include='*' \
  --selinux \
  --numeric-owner \
  -C "$SRC" .

```
## Step 2: extract the tar 
```
DEST="/root/docker-compose/volumes"  # where to restore

mkdir -p "$DEST"
tar -xpf "$OUT" \
  --acls \
  --xattrs --xattrs-include='*' \
  --selinux \
  --numeric-owner --same-owner \
  -C "$DEST"

```
*************************************************
## Tar with specific file
```
sudo tar \
  --create \
  --file /tmp/dc1_backup_$(date +%F).tar \
  --preserve-permissions \
  --acls \
  --xattrs --xattrs-include='*' \
  --selinux \
  --numeric-owner \
  docker-compose.yaml rsync.sh scripts volumes
```

## exact tar
```
sudo tar \
  --extract \
  --file /tmp/dc1_backup_2026-01-26.tar \
  --preserve-permissions \
  --same-owner \
  --acls \
  --xattrs --xattrs-include='*' \
  --selinux \
  -C /root
```
  extract in root directory
```
