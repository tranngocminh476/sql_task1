# Trần Ngọc Minh

1.Cài đặt sql server developer:

<img width="1919" height="1079" alt="1" src="https://github.com/user-attachments/assets/2e680b06-0962-4662-8f60-9c49ea9ccbe8" />

2.Cấu hình cho SQL Server làm việc ở cổng động(Dynamic Port), TCP(36020):

<img width="1919" height="1078" alt="2" src="https://github.com/user-attachments/assets/d2e52841-3781-402b-9829-93c61b00aaaf" />


3.Kiểm tra xem Service SQL Server bằng Command Prompt:
```powershell
netstat -ano | findstr LISTENING
```

<img width="1481" height="753" alt="3" src="https://github.com/user-attachments/assets/25934522-a483-4758-8d0a-160e1811fa10" />


4. Cài Đặt SQL Server Management Studio:

<img width="1637" height="902" alt="4" src="https://github.com/user-attachments/assets/ef63da3a-f1f9-4d43-b49c-5618f4450bbb" />


5. Chạy phần mềm ssms để Đăng nhập vào SQL Server bằng 2 cách:

Windows Authentication:

<img width="1919" height="1079" alt="5" src="https://github.com/user-attachments/assets/275de197-8b75-4089-ad7c-41eeaa2a05d3" />


SQL Server Authentication:

<img width="1919" height="1079" alt="5 1" src="https://github.com/user-attachments/assets/b5c066a4-f43c-4900-a387-1dcf61d53803" />


6. File đã tạo ra database:

<img width="1919" height="1079" alt="6" src="https://github.com/user-attachments/assets/7c2dcd4b-4da3-467d-8adf-9f93194fa5b8" />


7. Tạo bảng dữ liệu và Primary Key(masv):

<img width="1919" height="1079" alt="7" src="https://github.com/user-attachments/assets/fca15b2b-55ef-4db6-a62c-483fe58e38dc" />


8. Import dữ liệu từ file csv mẫu vào bảng:

<img width="1919" height="1079" alt="8" src="https://github.com/user-attachments/assets/26730f01-87a4-46ff-9de1-9f93b4ce0856" />


9. Kiểm tra xem số dòng của bảng sau khi import: 12020 dòng:
```powershell
SELECT COUNT(*) AS SoDong FROM svien;
```
<img width="1914" height="1079" alt="9" src="https://github.com/user-attachments/assets/72abeb16-3f91-438e-8e7d-56c4562b57b1" />


10. Thêm 1 row vào bảng với dữ liệu là thông tin sinh viên:
```powershell
INSERT INTO svien (masv, hotensv, malop, ngaysinh, noisinh, diachi) 
VALUES ('K235480106050', N'Trần Ngọc Minh','K59KMT','14/03/2005', N'Bắc Ninh', N'Bắc Ninh');
SELECT * FROM svien Where masv='K235480106050';
```
<img width="1919" height="1079" alt="10" src="https://github.com/user-attachments/assets/43259cc9-225f-4f75-a67d-0599ebe66237" />


11. Cập nhật trường noisinh thành 'Sao Hoả' cho những dòng có noisinh và diachi đề là null:
```powershell
UPDATE svien
SET NoiSinh = N'Sao Hoả'
WHERE NoiSinh = 'NULL' AND DiaChi = 'NULL';
```

<img width="1910" height="1079" alt="11" src="https://github.com/user-attachments/assets/a84be435-0652-4b39-8012-deb50ddc7abe" />


12. Tạo bảng SaoHoa gồm những sinh viên có nơi sinh ở 'Sao Hoả':
```powershell
SELECT * INTO SaoHoa
FROM svien
WHERE NoiSinh = N'Sao Hoả';
```

<img width="1919" height="1079" alt="12" src="https://github.com/user-attachments/assets/55842719-8be1-4008-a363-2e3f7d87b09a" />


13. Gõ lệnh xoá (delete) trong bảng SaoHoa những sinh viên cùng họ:
```powershell
DELETE FROM SaoHoa 
WHERE HoTenSV LIKE N'Trần%';
```

<img width="1919" height="1079" alt="13" src="https://github.com/user-attachments/assets/58dcd9fe-83ca-4629-badf-5f7a3fcc134d" />


14. Xuất toàn bộ kết quả của các bước 6,7,8,9,10,11,12,13 ra file dulieu.sql:

<img width="1919" height="1079" alt="14 1" src="https://github.com/user-attachments/assets/cfbf92bd-90c2-45be-a2bf-137f554fc89f" />

<img width="1919" height="1079" alt="14 2" src="https://github.com/user-attachments/assets/24010810-3b27-42f0-920b-7b67a80a24a2" />


15. Xoá csdl đã tạo, kiểm tra tại path:

<img width="1919" height="1079" alt="15 1" src="https://github.com/user-attachments/assets/69ea3dd8-c666-4587-98a8-ef582ab45885" />

<img width="1919" height="1079" alt="15 2" src="https://github.com/user-attachments/assets/4b1f082b-c22a-4a06-8455-463de878cd73" />


16. Mở file dulieu.sql của bước 14, chạy toàn bộ các lệnh:
Kiểm tra database từ file dulieu.sql giữ nguyên cấu trúc cũ:

<img width="1919" height="1079" alt="16 1" src="https://github.com/user-attachments/assets/27c6a3bf-1430-430f-86c2-513e83a99c1e" />

Kiểm tra dữ liệu các bảng khi tạo lại:

<img width="1919" height="1079" alt="16 2" src="https://github.com/user-attachments/assets/bbbf41cc-8356-4f7b-953a-4bc4dd10fbd5" />


17. Upload file dulieu.sql lên github repository:

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/88093bbe-1266-485e-8b1b-7259243cef4a" />
