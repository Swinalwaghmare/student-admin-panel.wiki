# ⚙️ **Backend Guide**

Follow this guide to build and run the **Spring Boot backend** on your server. 🚀

---

## 🧑‍💻 **1. Switch to root user**

```
sudo su -
```

---

## 📥 **2. Install Git**

```
yum install git -y
```

---

## 🛠️ **3. Install Maven**

```
yum install maven -y
```

---

## 📦 **4. Clone the backend repository**

```
git clone https://github.com/Swinalwaghmare/student-admin-panel.git
```

---

## 📂 **5. Go inside the project folder**

```
cd student-admin-panel
```

---

## 📄 **6. Verify that `pom.xml` exists**

```
ls
```

If `pom.xml` is visible, you can build the project.

---

## 🧱 **7. Build the Spring Boot application**

```
mvn clean package -Dspring.profiles.active=build
```

This will generate a `.jar` file inside the **target/** folder.

---

## 📁 **8. Move the JAR file to the root directory**

```
mv target/datastore-0.0.7.jar /root
```
---

## 🌐 **9. Configure Database Environment Variables**

### 📁 **Go to root file**

```
cd ..
```

### 🔗 **Database URL**

(Set the MySQL RDS connection URL)

```
export SPRING_DATASOURCE_URL="jdbc:mysql://database-1.cx44kmwwyqgy.us-east-1.rds.amazonaws.com:3306/datastore?createDatabaseIfNotExist=true"
```

### 👤 **DB Username**

```
export SPRING_DATASOURCE_USERNAME="admin"
```

### 🔐 **DB Password**

```
export SPRING_DATASOURCE_PASSWORD="Cloud123"
```

### 📝 **Hibernate Dialect**

(Tells Hibernate to use MySQL 8 SQL syntax)

```
export SPRING_JPA_PROPERTIES_HIBERNATE_DIALECT="org.hibernate.dialect.MySQL8Dialect"
```

---

## ▶️ **10. Run the Spring Boot JAR in production mode**

Runs the application in the background and sends logs to `/var/log/app/nohup.out`

```
nohup java -Dspring.profiles.active=prod -jar datastore-0.0.7.jar > /var/log/app/nohup.out 2>&1 &
```

Check the process is running or not, if it is not rerun the above command `nohup`

```
ps aux | grep jar
```


---

## 🎉 Backend is now running!
