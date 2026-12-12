# Dbm400-
Network authentication and Os mapping


#!/bin/bash

# DBM 400 PROJECT
# STUDENT 1: NETWORK AUTHENTICATION & OS MAPPING
# PostgreSQL 16

set -e

echo "===== STUDENT 1 CONFIGURATION ====="

# STEP 1: Check PostgreSQL
sudo -u postgres psql -d postgres -c "SELECT version();"

# STEP 2: Get configuration file locations
IDENT_FILE=$(sudo -u postgres psql -tAc "SHOW ident_file;" | xargs)
HBA_FILE=$(sudo -u postgres psql -tAc "SHOW hba_file;" | xargs)

echo "Identity file: $IDENT_FILE"
echo "Authentication file: $HBA_FILE"

# STEP 3: Back up configuration files
sudo cp -a "$IDENT_FILE" "$IDENT_FILE.student1.backup"
sudo cp -a "$HBA_FILE" "$HBA_FILE.student1.backup"

# STEP 4: Configure pg_ident.conf
if ! sudo grep -q "^dbm_peer_map[[:space:]]" "$IDENT_FILE"; then
    echo "" | sudo tee -a "$IDENT_FILE"
    echo "# DBM 400 Student 1" | sudo tee -a "$IDENT_FILE"
    echo "dbm_peer_map postgres postgres" | sudo tee -a "$IDENT_FILE"
fi

# STEP 5: Configure pg_hba.conf
if ! sudo grep -q "map=dbm_peer_map" "$HBA_FILE"; then
    TEMP_FILE=$(mktemp)

    {
        echo "# DBM 400 Student 1"
        echo "local all postgres peer map=dbm_peer_map"
        echo "hostssl proj1_health all 127.0.0.1/32 scram-sha-256"
        echo "hostssl proj1_health all ::1/128 scram-sha-256"
        cat "$HBA_FILE"
    } > "$TEMP_FILE"

    sudo cp "$TEMP_FILE" "$HBA_FILE"
    sudo chown postgres:postgres "$HBA_FILE"
    sudo chmod 600 "$HBA_FILE"
    rm "$TEMP_FILE"
fi

# STEP 6: Check SSL settings
echo "===== SSL CONFIGURATION ====="

sudo -u postgres psql -d postgres -c "SHOW ssl;"
sudo -u postgres psql -d postgres -c "SHOW ssl_cert_file;"
sudo -u postgres psql -d postgres -c "SHOW ssl_key_file;"
sudo -u postgres psql -d postgres -c "SHOW ssl_ca_file;"

# STEP 7: Reload PostgreSQL configuration
echo "===== RELOADING CONFIGURATION ====="

sudo -u postgres psql -d postgres \
-c "SELECT pg_reload_conf();"

# STEP 8: Check pg_hba.conf rules
echo "===== HBA RULE VERIFICATION ====="

sudo -u postgres psql -d postgres -c \
"SELECT line_number, type, database, user_name,
address, auth_method, error
FROM pg_hba_file_rules
ORDER BY line_number;"

# STEP 9: Check identity mappings
echo "===== IDENTITY MAPPING VERIFICATION ====="

sudo -u postgres psql -d postgres -c \
"SELECT * FROM pg_ident_file_mappings;"

# STEP 10: Test local peer login
echo "===== LOCAL PEER LOGIN TEST ====="

sudo -u postgres psql -U postgres -d proj1_health \
-c "SELECT current_user, current_database();"

echo "===== STUDENT 1 SCRIPT FINISHED ====="
