1. Phân tích lý do prompt thô dễ bỏ sót lỗi
	Đoạn mã hoàn toàn hợp lệ trong Java. Không có biến nào chưa khai báo, không sai kiểu dữ liệu, không có nguy cơ chạy quá chỉ số mảng (ArrayIndexOutOfBoundsException). Khi không có tín hiệu cảnh báo (Warning/Compile Error), AI theo quán tính dễ kết luận "Code nhìn ổn, không có lỗi cú pháp"
	Nếu không ép AI phải chạy thử bằng tay (Dry-run) với một tập dữ liệu biên nguy hiểm, AI thường chỉ đọc lướt qua cấu trúc lặp lồng nhau lặp đi lặp lại thông thường và mặc định hiểu rằng "đây là thuật toán so sánh cặp (Brute Force) chuẩn"
	AI có xu hướng đọc ghi chú hoặc tên hàm (findDuplicate) rồi tự suy diễn là code đang chạy đúng mục đích đó, thay vì đi sâu vào phân tích từng bước nhảy của biến j
	 
2. Nội dung Prompt tối ưu mới thiết  kế 
	Hãy đóng vai trò là một Chuyên gia Kiểm toán Mã nguồn Senior (Code Auditor).[Ngữ cảnh & Vấn đề]Tôi có một hàm Java dùng để tìm phần tử trùng lặp đầu tiên trong mảng:Javapublic class DuplicateFinder {
    public static Integer findDuplicate(int[] arr) {
        for (int i = 0; i < arr.length; i++) {
            for (int j = i; j < arr.length; j++) {
                if (arr[i] == arr[j]) {
                    return arr[i];
                }
            }
        }
        return null;
    }
}
Khi tôi truyền vào mảng int[] arr = {1, 2, 3, 4}; (mảng hoàn toàn không có phần tử trùng lặp), hàm ngay lập tức trả về kết quả là 1 (tức arr[0]), thay vì phải trả về null.[Mục tiêu & Ràng buộc]Hãy chỉ ra chính xác vị trí và nguyên nhân tại sao lỗi logic trên lại xảy ra dựa vào ca kiểm thử tôi đã cung cấp.Viết lại hàm findDuplicate để sửa triệt để lỗi này.Ràng buộc hiệu năng: Không sử dụng 2 vòng lặp lồng nhau nữa ($O(N^2)$). Hãy tối ưu thuật toán bằng cách sử dụng cấu trúc dữ liệu HashSet để đưa độ phức tạp thời gian về mức tuyến tính $O(N)$. Giữ nguyên kiểu dữ liệu đầu vào và đầu ra (Integer).[Định dạng đầu ra]Giải thích ngắn gọn lỗi logic và cung cấp khối mã nguồn Java hoàn chỉnh, sạch sẽ.
3. Mã nguồn Java đã sửa hoàn chỉnh sử dụng HashSet do AI sinh ra


import java.util.HashSet;
import java.util.Set;

/**
 * Lớp tìm kiếm phần tử trùng lặp đã được tối ưu hiệu năng.
 */
public class DuplicateFinder {

    /**
     * Tìm phần tử trùng lặp đầu tiên xuất hiện trong mảng.
     * * @param arr Mảng số nguyên đầu vào
     * @return Phần tử trùng lặp đầu tiên tìm thấy, hoặc null nếu mảng không có lỗi
     */
    public static Integer findDuplicate(int[] arr) {
        // Kiểm tra điều kiện biên: Mảng null hoặc rỗng thì không có phần tử trùng
        if (arr == null || arr.length == 0) {
            return null;
        }

        // Sử dụng HashSet để lưu trữ các phần tử đã duyệt qua
        // Độ phức tạp không gian (Space Complexity): O(N)
        Set<Integer> seenNumbers = new HashSet<>();

        for (int num : arr) {
            // Nếu con số này đã tồn tại trong Set, nghĩa là ta đã tìm thấy phần tử trùng lặp đầu tiên
            if (seenNumbers.contains(num)) {
                return num; // Trả về ngay (Return sớm)
            }
            // Nếu chưa có, thêm số này vào Set để kiểm tra cho các vòng lặp sau
            seenNumbers.add(num);
        }

        // Trả về null nếu đã duyệt hết mảng mà không tìm thấy bất kỳ cặp trùng nào
        return null;
    }
}
