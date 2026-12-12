
# DBM 400 
# PostgreSQL Verification Commands

# 1. Check PostgreSQL version
sudo -u postgres psql -d postgres -c "SELECT version();"

# 2. Check SSL status
sudo -u postgres psql -d postgres -c "SHOW ssl;"

# 3. Check identity mapping
sudo -u postgres psql -d postgres -c "SELECT * FROM pg_ident_file_mappings;"

# 4. Check authentication rules
sudo -u postgres psql -d postgres -c "SELECT * FROM pg_hba_file_rules;"

# 5. Reload configuration
sudo -u postgres psql -d postgres -c "SELECT pg_reload_conf();"

# 6. Test local peer login
sudo -u postgres psql -U postgres -d proj1_health -c "SELECT current_user, current_database();"
