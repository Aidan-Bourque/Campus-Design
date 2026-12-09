# Campus Network Design

## Prerequisites

 - Docker installed
 - Containerlab installed

## Build Docker Images

#### Juiceshop

```
docker build -t custom-juiceshop:latest ./images/juiceshop
```

#### ModSec

```
docker build -t custom-waf:latest ./images/modsec
```

## Deploy

```
sudo clab deploy -t lab.clab.yml
```

## Conduct Tests

### Test 1: Legitimate Bulletin Web Access (Student to WAF)

```
docker exec -it clab-campus-network-security-student-client curl -s -o /dev/null -w "%{http_code}" http://10.10.40.80:8080/
```

Expected output of: 200

### Test 2: ModSecurity WAF Interception of SQL Injection

```
docker exec -it clab-campus-network-security-student-client curl -s -o /dev/null -w "%{http_code}" "http://10.10.40.80:8080/rest/user/login?email='OR'1'='1"
```

Expected output of: 403

### Test 3: Authorized Grading DB Access (Faculty Subnet)

```
docker exec -it clab-campus-network-security-faculty-client nc -zv -w 3 10.10.40.100 5432
```

Expected output of: open / connection succeeded

### Test 4: Unauthorized Grading DB Access Block (Student Subnet)

```
docker exec -it clab-campus-network-security-student-client nc -zv -w 3 10.10.40.100 5432
```

Expected output of: Connection timeout / failure

### Test 5: SSH Privilege Validation (IT Admin Host Allowed)

```
docker exec -it clab-campus-network-security-admin-client nc -zv -w 3 10.10.40.100 22
```

Expected output of: Connection refused (packet reaches target, confirming rule allows traversal, but port 22 is unlistened on DB)

### Test 6: SSH Privilege Restriction (Student Host Blocked)

```
docker exec -it clab-campus-network-security-student-client nc -zv -w 3 10.10.40.100 22
```

Expected output of: Connection timeout / failure (dropped by router firewall)


## Clean-up

Tear down the lab

```
sudo clab destroy -t lab.clab.yml
```