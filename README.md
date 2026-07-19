# Kubernetes Init Container for Pre-Deployment Database Setup

## Lab 16: Kubernetes Init Container for Pre-Deployment Database Setup

This lab demonstrates how to use an init container to automatically create the `ivolve` database and grant permissions before the main application starts.

### 1. Modify the Node.js Deployment to Include an Init Container

The init container:
- Uses a MySQL client image (`mysql:5.7`)
- Receives DB connection parameters from ConfigMap/Secret
- Creates the `ivolve` database
- Grants the app user all access on the database

```bash
kubectl apply -f nodejs-deployment-init.yaml
```

**nodejs-deployment-init.yaml:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nodejs-app
  namespace: ivolve
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nodejs
  template:
    metadata:
      labels:
        app: nodejs
    spec:
      tolerations:
        - key: "node"
          operator: "Equal"
          value: "worker"
          effect: "NoSchedule"
      initContainers:
        - name: init-db
          image: mysql:5.7
          command: ['sh', '-c']
          args:
            - |
              until mysql -h $DB_HOST -u root -p$MYSQL_ROOT_PASSWORD -e "SELECT 1"; do
                echo "Waiting for MySQL..."
                sleep 5
              done
              mysql -h $DB_HOST -u root -p$MYSQL_ROOT_PASSWORD -e "
                CREATE DATABASE IF NOT EXISTS ivolve;
                CREATE USER IF NOT EXISTS '$DB_USER'@'%' IDENTIFIED BY '$DB_PASSWORD';
                GRANT ALL PRIVILEGES ON ivolve.* TO '$DB_USER'@'%';
                FLUSH PRIVILEGES;
              "
              echo "Database and user setup complete!"
          env:
            - name: DB_HOST
              valueFrom:
                configMapKeyRef:
                  name: mysql-config
                  key: DB_HOST
            - name: DB_USER
              valueFrom:
                configMapKeyRef:
                  name: mysql-config
                  key: DB_USER
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: mysql-secret
                  key: DB_PASSWORD
            - name: MYSQL_ROOT_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: mysql-secret
                  key: MYSQL_ROOT_PASSWORD
      containers:
        - name: nodejs
          image: omarkarem/ivolve-app-lab9:1.0
          ports:
            - containerPort: 3000
          env:
            - name: DB_HOST
              valueFrom:
                configMapKeyRef:
                  name: mysql-config
                  key: DB_HOST
            - name: DB_USER
              valueFrom:
                configMapKeyRef:
                  name: mysql-config
                  key: DB_USER
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: mysql-secret
                  key: DB_PASSWORD
          volumeMounts:
            - name: app-logs
              mountPath: /app/logs
      volumes:
        - name: app-logs
          persistentVolumeClaim:
            claimName: app-logs-pvc
```

### 2. Verify the Init Container Ran Successfully

```bash
kubectl get pods -n ivolve
kubectl logs nodejs-app-b6d97f7d4-6r7rh init-db -n ivolve
```

### 3. Connect to MySQL to Verify

```bash
kubectl exec -it mysql-statefulset-0 -n ivolve -- mysql -u root -p
```

Inside the MySQL shell:
```sql
SHOW DATABASES;
SELECT user, host FROM mysql.user WHERE user = 'omarkarem';
SHOW GRANTS FOR 'omarkarem'@'%';
```
