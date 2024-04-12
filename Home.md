# **GROUP #19: Final Exam Xây dựng ứng dụng quản lý khách sạn.**

Thành viên :

Nguyễn Gia Bảo (23010383)

ID: KURO2303 (https://github.com/KURO2303)

Chữ ký: 

Bùi Minh Đức (23010513)

ID: ducbui2005hadd (https://github.com/ducbui2005hadd)

Chữ ký:

  Bài tập lớn: Bài 01: 
 Xây dựng ứng dụng quản lý khách sạn.

 Yêu cầu:
 + Giao diện cửa sổ JavaFX.

 + Có chức năng quản lý phòng.

  * + Thêm, sửa, xóa phòng.

  * + Liệt kê phòng còn trống hay không còn trống. - Có chức năng đặt phòng, trả phòng.

  * + Khi xử lý chức năng này cần có thêm thông tin khách hàng đặt phòng. - Dữ liệu được lưu trữ xuống file nhị phân
 
  * + Cần tạo các lớp liên quan đến “phòng” để đọc, ghi xuống file.

 + Khi làm việc với dữ liệu trong bộ nhớ, dữ liệu cần được lưu trữ dưới dạng các Collection tùy chọn như ArrayList, LinkedList, Map, ....

 + Sinh viên có thể thêm các chức năng vào chương trình để ứng dụng phong phú hơn bằng cách tìm hiểu về bài toán quản lý khách sạn (tùy chọn).

***
# 1. Giới thiệu 

Sau thời kì COVID-19, ngành du lịch có xu hướng hồi phục và phát triển nhanh chóng. Nhiều hình thức du lịch được các quốc gia tìm hiểu và khai thác. Đi kèm với đó, các dịch vụ lưu trú như khách sạn cũng có nhu cầu phát triển. Vậy nên, nhóm 19 mong muốn phát triển một phần mềm quản lí khách sạn nhằm phục vụ cho nhu cầu đó. Mục tiêu của nhóm nhằm giảm tối đa tài nguyên để tiết kiệm chi phí, đồng thời tăng hiệu quả quản lí khách sạn sao cho nhanh chóng và tiện lợi nhất.

Nhóm em quyết định làm bài tập về xây dựng quản lí khách sạn với 2 mục tiêu chính:

1. Có thể đọc hiểu và thực hành các bài tập về lập trình hướng đối tượng (OOP)

2. Có thể làm và xây dựng ứng dụng bằng JavaFX và các ứng dụng liên quan




***
# 2. Sơ đồ khối: 

## 2.1 UML Component Diagram

![image](https://github.com/KURO2303/KuRo/assets/160729722/0362cef0-e961-46fb-a8b1-b999eccd47ba)

## 2.2 UML Sequence Diagram

![image](https://github.com/KURO2303/KuRo/assets/160729722/fad48956-e179-4ced-a948-d597572982bf)


## 2.3 UML Guest Activity Diagram

![image](https://github.com/KURO2303/KuRo/blob/main/GuestUMLDiagram.drawio.png)

## 2.4 UML Employee Activity Diagram

![image](https://github.com/KURO2303/FinalExam/blob/main/EmployeeActivitice.png)

***
# 3. Giao diện 

## 3.1 Màn hình chính

![image](https://github.com/KURO2303/FinalExam/blob/main/ManHinhChinh.png)

_Màn hình chính cho 2 lựa chọn đăng nhập: Dành cho Khách hàng (Guest) hoặc dành cho Nhân viên và quản lý khách sạn (Employee)_

## 3.2 Màn hình chính dành cho Khách hàng (Guest)

![image](https://github.com/KURO2303/FinalExam/blob/main/ManHinhKhachHang.png)

_Màn hình chính dành cho khách có giao diện đơn giản thoải mái để tiện lợi hơn cho khách hàng trong việc đăng kí phòng cũng như hủy, trả phòng._

### 3.2.a Chức năng xem phòng (View room)

![image](https://github.com/KURO2303/FinalExam/blob/main/ViewRoom.png)

### 3.2.b Chức năng đặt phòng (Book a room)

_Khi đặt phòng sẽ có một phiếu điền thông tin như sau:_

![image](https://github.com/KURO2303/FinalExam/blob/main/DatPhong.png)

_Nếu như khách hàng điền thiếu thông tin hoặc điền sai thông tin bất kì, một thông báo sẽ hiện ra:_

![image](https://github.com/KURO2303/FinalExam/blob/main/NoIn4.png)

_Nếu như điền đầy đủ thông tin, ví dụ như phiếu dưới đây, yêu cầu đặt phòng sẽ được gửi đi:_

![image](https://github.com/KURO2303/FinalExam/blob/main/HaveIn4.png)

### 3.2.c Chức năng hủy phòng (Cancel Booking)

_Khi chưa có thông tin đặt phòng hoặc thông tin không chính xác, khi hủy phòng sẽ hiện lên thông báo:_

![image](https://github.com/KURO2303/FinalExam/blob/main/CancelBookingNoIn4.png)

_Khi thông tin đặt phòng đã được nhận và có lệnh hủy đặt phòng, thông báo sẽ hiện ra:_

![image](https://github.com/KURO2303/FinalExam/blob/main/AreYouWannaCancel.png)

_Nếu chọn "Yes" một thông báo đã hủy phòng sẽ hiện ra:_

![image](https://github.com/KURO2303/FinalExam/blob/main/Canceled.png)

_Nếu chọn "No", khách vẫn sẽ ở lại trang chính của khách hàng._

## 3.3 Màn hình chính dành cho Nhân viên và quản lý khách sạn (Employee)

![image](https://github.com/KURO2303/FinalExam/blob/main/ManHinhEmployee.png)

_Màn hình chính của Employee giúp nhân viên có thể thêm khách, từ chối nhận khách cũng như in hóa đơn tiền phòng._

### 3.3.a Nhận - từ chối đơn đặt phòng của khách

_Khi có đơn đặt phòng của khách sẽ hiện ra ở cửa sổ "Add":_

![image](https://github.com/KURO2303/FinalExam/blob/main/EmployeeAdd.png)

_Nếu như ấn "Add" thông tin của khách sẽ được nhận_

_Nếu như ấn "Reject" bên phía khách hàng sẽ nhận được thông báo sau:_

![image](https://github.com/KURO2303/FinalExam/blob/main/RejectGuest.png)

### 3.3.b In hóa đơn (Print Bill)

![image](https://github.com/KURO2303/FinalExam/blob/main/PrintScreen.png)

_Ấn vào "Bill to", một hóa đơn đầy đủ thông tin của khách hàng sẽ hiện ra, ví dụ:_

![image](https://github.com/KURO2303/FinalExam/blob/main/FullBill.png)

_Sau khi ấn "Print" một thông báo sẽ hiện ra:_

![image](https://github.com/KURO2303/FinalExam/blob/main/EndEmployee.png)

***
# 4.Code

_Để gọi các FXML khác nhau, ví dụ như [Employee Interfaces}:_

```Java
 @FXML
    void ViewClicked(ActionEvent event) throws IOException {//OPEN RoomList.fxml
        Parent ViewInterface = FXMLLoader.load(getClass().getResource("RoomList.fxml"));
        Scene NewViewScene = new Scene(ViewInterface); 
        Stage window = (Stage)((Button) event.getSource()).getScene().getWindow(); 
        window.setScene(NewViewScene);
        window.show();
    }
```

_Để Login vào Employee, nhóm đã dùng vòng lặp if-else để kiểm tra tính chính xác của Username và Password:_

```Java
@FXML
    void LoginClicked(ActionEvent event) {//LOGIN CHECK
        String username = hiUser.getText();
        String password = hiPass.getText();
        if (username.equals("DucK123") && password.equals("123456")){
            try {
                Parent mainInterface = FXMLLoader.load(getClass().getResource("MI.fxml"));
                Scene mainScene = new Scene(mainInterface); 
                Stage window = (Stage)((Button) event.getSource()).getScene().getWindow(); 
                window.setScene(mainScene);
                window.show();
            } catch (IOException e) {}
        } else{
            try {
                FXMLLoader loader = new FXMLLoader(getClass().getResource("Invalid.fxml"));
                Parent root = loader.load();
                Scene scene = new Scene(root);
                Stage stage = (Stage) ((Button) event.getSource()).getScene().getWindow();
                stage.setScene(scene);
                stage.show();
            } catch (IOException e) {}
        }
    }
```
***

# 5.Tài liệu tham khảo 

- [Thinking In Java 4th Edition, Bruce Eckel](https://nglthu.github.io/Books/java/BruceEckel_Thinking_in_Java_4th_Edition.pdf)
- [Java 17 Documentation, Oracle](https://docs.oracle.com/en/java/javase/17/)
- [JavaFX Documentation](https://docs.oracle.com/javase/8/javase-clienttechnologies.htm)
- Giáo trình Lập trình hướng đối tượng, Khoa CNTT, ĐH Phenikaa 