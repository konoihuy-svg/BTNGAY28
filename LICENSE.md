-- PHẦN 2: ĐỊNH NGHĨA DỮ LIỆU - DDL

CREATE DATABASE SalesManagement;
GO
USE SalesManagement;
GO

CREATE TABLE Product (
    MaSP VARCHAR(10) PRIMARY KEY,
    TenSP NVARCHAR(100),
    HangSanXuat NVARCHAR(50),
    DonGia DECIMAL(18, 2),
    SoLuongTon INT
);

CREATE TABLE Customer (
    MaKH VARCHAR(10) PRIMARY KEY,
    HoTen NVARCHAR(100),
    Email VARCHAR(50),
    SoDienThoai VARCHAR(15),
    DiaChi NVARCHAR(200)
);

CREATE TABLE Orders (
    MaDH VARCHAR(10) PRIMARY KEY,
    MaKH VARCHAR(10),
    NgayDatHang DATE,
    TongTien DECIMAL(18, 2),
    FOREIGN KEY (MaKH) REFERENCES Customer(MaKH)
);

CREATE TABLE Order_Detail (
    MaDH VARCHAR(10),
    MaSP VARCHAR(10),
    SoLuongMua INT,
    GiaBan DECIMAL(18, 2),
    PRIMARY KEY (MaDH, MaSP),
    FOREIGN KEY (MaDH) REFERENCES Orders(MaDH),
    FOREIGN KEY (MaSP) REFERENCES Product(MaSP)
);

ALTER TABLE Orders ADD GhiChu NVARCHAR(255);

EXEC sp_rename 'Product.HangSanXuat', 'NhaSanXuat', 'COLUMN';

-- DROP TABLE Order_Detail;
-- DROP TABLE Orders;


-- PHẦN 3: THAO TÁC DỮ LIỆU - DML

INSERT INTO Product VALUES 
('P01', 'MacBook Air M2', 'Apple', 25000000, 10),
('P02', 'iPhone 15 Pro', 'Apple', 28000000, 15),
('P03', 'Màn hình Dell', 'Dell', 12000000, 8),
('P04', 'Bàn phím cơ', 'Akko', 1500000, 20),
('P05', 'Chuột Logitech', 'Logitech', 800000, 30);

INSERT INTO Customer VALUES 
('KH01', 'Nguyen Van A', 'vana@gmail.com', '0912345678', 'Ha Noi'),
('KH02', 'Tran Thi B', 'thib@gmail.com', NULL, 'TP HCM'),
('KH03', 'Le Van C', 'vanc@gmail.com', '0988888888', 'Da Nang'),
('KH04', 'Pham Minh D', 'minhd@gmail.com', NULL, 'Can Tho'),
('KH05', 'Hoang Thu E', 'thue@gmail.com', '0977777777', 'Hai Phong');

INSERT INTO Orders VALUES 
('DH001', 'KH01', '2023-10-01', 25000000, NULL),
('DH002', 'KH03', '2023-10-05', 12000000, NULL),
('DH003', 'KH05', '2023-10-10', 1500000, NULL),
('DH004', 'KH01', '2023-10-12', 28000000, NULL),
('DH005', 'KH03', '2023-10-15', 800000, NULL);

INSERT INTO Order_Detail VALUES 
('DH001', 'P01', 1, 25000000),
('DH002', 'P03', 1, 12000000),
('DH003', 'P04', 1, 1500000),
('DH004', 'P02', 1, 28000000),
('DH005', 'P05', 1, 800000);

UPDATE Product 
SET DonGia = DonGia * 1.1 
WHERE NhaSanXuat = 'Apple';

DELETE FROM Customer 
WHERE SoDienThoai IS NULL;


-- PHẦN 4: TRUY VẤN DỮ LIỆU - SELECT

SELECT * FROM Product 
WHERE DonGia BETWEEN 10000000 AND 20000000;

SELECT * FROM Orders 
WHERE MaDH = 'DH001';

SELECT DISTINCT c.HoTen, c.Email, c.SoDienThoai
FROM Customer c
JOIN Orders o ON c.MaKH = o.MaKH
JOIN Order_Detail od ON o.MaDH = od.MaDH
JOIN Product p ON od.MaSP = p.MaSP
WHERE p.TenSP = 'MacBook Air M2';
