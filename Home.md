### **GROUP #19: Final Exam Xây dựng ứng dụng quản lý khách sạn.**

Thành viên :

Nguyễn Gia Bảo

ID: KURO2303 (https://github.com/KURO2303)

Chữ ký: 

Bùi Minh Đức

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
### 1. Giới thiệu 

Nhóm em quyết định làm bài tập về xây dựng quản lí khách sạn với 2 mục tiêu chính:

1. Có thể đọc hiểu và thực hành các bài tập về lập trình hướng đối tượng (OOP)

2. Có thể làm và xây dựng ứng dụng bằng JavaFX và các ứng dụng liên quan


***
### 2. Sơ đồ khối: 

2.1 UML Sequence Diagram


![image](https://github.com/KURO2303/KuRo/assets/160729722/fad48956-e179-4ced-a948-d597572982bf)

2.2 UML Component Diagram

![image](https://github.com/KURO2303/KuRo/assets/160729722/0362cef0-e961-46fb-a8b1-b999eccd47ba)

2. Đăng nhập (Login)

2.1 Login Code

2.1.1 Guest's Login Code

2.1.2 Employee's Login Code


@FXML

    void LoginClicked(ActionEvent event) {  //LOGIN CHECK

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



2.2 Màn hình đăng nhập đầu tiên 

![image](https://github.com/KURO2303/FinalExam/blob/main/ManHinhChinh.png)

Màn hình đăng nhập cho 2 sự lựa chọn: Employee (Dành cho nhân viên và quản lí khách sạn) và Guest (Dành cho khách hàng)

2.2.1 Màn hình đăng nhập của Guest

Màn hình chính sau khi đăng nhập của Guest:

![image](https://github.com/KURO2303/FinalExam/blob/main/ManHinhKhachHang.png)

Màn hinh đăng nhập dành cho khách hàng (Guest) không cần tên đăng nhập và mật khẩu, do đó giúp khách hàng tiện lợi hơn trong việc đặt phòng.

2.2.2 Màn hình đăng nhập dành cho Employee:

Màn hình đăng nhập của Employee:

![image](https://github.com/KURO2303/FinalExam/blob/main/ManHinhEmployee.png)

Màn hình đăng nhập của nhân viên (Employee) cần tên đăng nhập và mật khẩu nhằm đảm bảo an toàn thông tin của khách sạn cũng như của khách hàng.

Username: DucK123

Password: 123456

3. Các chức năng cho khách hàng (Guest functions)

3.1 Guest Functions UML Diagram 

![image](https://github.com/KURO2303/KuRo/blob/main/GuestUMLDiagram.drawio.png)

3.2 Chức năng xem phòng (View Room)

![image](https://github.com/KURO2303/FinalExam/blob/main/ViewRoom.png)


