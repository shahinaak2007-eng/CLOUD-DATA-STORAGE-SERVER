# CLOUD-DATA-STORAGE-SERVER
CLOUD DATA STORAGE SERVER
## Aim

To create and configure an Amazon Relational Database Service (Amazon RDS) instance as a cloud data storage server, configure the required security settings, connect it to a web application, and perform database operations using the application.

## Algorithm / Steps

1. Create a Security Group for the RDS database.
2. Add an inbound rule to allow MySQL (Port 3306) access from the Web Security Group.
3. Create a DB Subnet Group using two Availability Zones.
4. Launch an Amazon RDS MySQL database instance.
5. Configure the database with the required identifier, username, password, storage, and instance class.
6. Associate the database with the created Security Group and Subnet Group.
7. Wait until the database status becomes **Available**.
8. Copy the RDS endpoint.
9. Open the web application using the provided Web Server IP address.
10. Enter the RDS endpoint, database name, username, and password.
11. Connect the application to the database.
12. Verify the connection by adding, editing, and deleting records in the Address Book application.

## Output

<img width="1917" height="1032" alt="Screenshot 2026-11-20 133216" src="https://github.com/user-attachments/assets/5fffe31b-df4e-4888-ba67-0698e02dc3f7" />
<img width="1917" height="1032" alt="Screenshot 2026-11-20 133216" src="https://github.com/user-attachments/assets/7accdee2-50f5-4887-85c8-0786e5f5998f" />
<img width="1912" height="1033" alt="Screenshot 2026-11-20 133332" src="https://github.com/user-attachments/assets/8e52ffe1-5494-4615-aec4-e88b04c9e217" />
<img width="1917" height="1040" alt="Screenshot 2026-11-20 134033" src="https://github.com/user-attachments/assets/2f513e1c-e3dc-4a7f-b002-60735de2b95f" />
<img width="1917" height="1027" alt="Screenshot 2026-11-20 133950" src="https://github.com/user-attachments/assets/a49bc50e-2f63-4e98-978f-7ad7383f4911" />
<img width="1907" height="1031" alt="Screenshot 2026-11-20 133349" src="https://github.com/user-attachments/assets/eb616b30-a421-4785-8d0f-69acf6c3289a" />
<img width="1915" height="342" alt="Screenshot 2026-11-20 134128" src="https://github.com/user-attachments/assets/573febcc-39e9-4c40-8105-7a070c68ce34" />
<img width="1915" height="342" alt="Screenshot 2026-11-20 134128" src="https://github.com/user-attachments/assets/6f397dc1-90ea-4614-9533-22d47c6808fc" />
<img width="1917" height="1027" alt="Screenshot 2026-11-21 082502" src="https://github.com/user-attachments/assets/eb45411e-680d-44f2-85ac-6bb520557a96" />
<img width="1917" height="1035" alt="Screenshot 2026-11-21 082826" src="https://github.com/user-attachments/assets/09c8df9a-7995-4bb2-ba51-dfb6f71fa06d" />
<img width="767" height="281" alt="Screenshot 2026-11-21 154547" src="https://github.com/user-attachments/assets/a2afef8a-4725-4cd2-8b8b-f8c316d2f5e7" />
<img width="767" height="240" alt="Screenshot 2026-11-21 154553" src="https://github.com/user-attachments/assets/fde74f13-0b93-46d1-a73a-694b322aadfb" />






## Result

Thus, an Amazon RDS database instance was successfully created and configured as a cloud data storage server. The database was securely connected to a web application, and data operations such as inserting, updating, and deleting records were successfully performed through the application.
