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
