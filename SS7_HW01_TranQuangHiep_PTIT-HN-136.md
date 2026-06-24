ĐÁP ÁN LỰA CHỌN: Phương án B
🔬 PHÂN TÍCH CHI TIẾT PHƯƠNG ÁN B (TẠI SAO TỐI ƯU NHẤT)
Phương án B là một prompt mẫu mực được thiết kế theo kỹ thuật Prompt Engineering nâng cao, áp dụng cấu trúc định hình ngữ cảnh (Role-playing), phân tách cấu phần kỹ thuật rõ ràng và kích hoạt tư duy chuỗi suy nghĩ (Chain-of-Thought - CoT).

1. Phân tích dựa trên 4 cấu phần kỹ thuật (Input, Processing, Output, Language)
   Input (Đầu vào) rõ ràng: Prompt xác định chính xác định dạng dữ liệu (chuỗi XML) và chi tiết cấu trúc bên trong của từng nút giao dịch (<id>, <amount>, <status>). Điều này giúp AI không phải "đoán" cấu trúc tag XML.

Processing (Logic xử lý) chặt chẽ: Chỉ định rõ thư viện sử dụng (DOM hoặc SAX), thiết lập cụ thể các quy tắc kinh doanh (amount > 0, id không rỗng) kèm theo hành động tương ứng (ném ngoại lệ InvalidTransactionException). Đặc biệt, prompt đã dự phòng trước các ngoại lệ kỹ thuật (XMLStreamException, ParserConfigurationException) giúp code không bị "chết đứng" khi gặp XML lỗi.

Output (Đầu ra) chuẩn hóa: Xác định cấu trúc trả về tường minh là List<TransactionDTO> và định nghĩa luôn TransactionDTO là một Java record (tính năng hiện đại, bất biến).

Language (Ngôn ngữ/Bối cảnh): Định hình phiên bản cụ thể là Java 17 và gán vai trò Java Tech Lead cho AI. Điều này ép AI phải sử dụng các cú pháp tối ưu nhất của Java 17 (như record, switch expression, text blocks nếu cần) và tuân thủ các clean code standards.

2. Kỹ thuật Dry-run CoT (Chain-of-Thought)
   Đây là "vũ khí tối mật" của phương án B. Bằng cách yêu cầu AI thực hiện quy trình 3 bước (Mã giả -> Dry-run với dữ liệu lỗi -> Viết code), prompt đã:

Ép AI phải lập luận logic trước khi sinh code, giảm thiểu tối đa hiện tượng "ảo tưởng" (hallucination).

Bước Dry-run với ca dữ liệu lỗi (thiếu thẻ đóng </id>) ép AI phải tự kiểm tra xem cơ chế bắt lỗi XML (XML Parsing) của thuật toán mình phác thảo có hoạt động thực sự hiệu quả hay không trước khi hiện thực hóa thành code.

❌ PHÂN TÍCH LÝ DO LOẠI TRỪ CÁC PHƯƠNG ÁN CÒN LẠI
Phương án A: Quá mơ hồ (Under-specification)
Nhược điểm: Đây là dạng prompt "mì ăn liền", thiếu hụt hoàn toàn 4 cấu phần kỹ thuật cơ bản. Không chỉ định phiên bản Java, không định nghĩa cấu trúc XML, không chỉ rõ quy tắc kiểm duyệt dữ liệu biên là gì (amount > 0, id rỗng).

Nguy cơ lỗi logic khi AI thực thi: AI sẽ tự giả định cấu trúc XML và tự chọn cách bắt lỗi theo ý nó (ví dụ: trả về null thay vì ném InvalidTransactionException). Code sinh ra thường sẽ sơ sài, thiếu tính thực tế và dễ bị crash khi gặp chuỗi XML lỗi định dạng.

Phương án C: Sai lệch yêu cầu và "Tối ưu hóa sớm" (Premature Optimization)
Nhược điểm: Prompt này vi phạm nghiêm trọng yêu cầu của đề bài. Đề bài yêu cầu ném ngoại lệ khi gặp giao dịch không hợp lệ, nhưng phương án C lại yêu cầu bỏ qua các dòng lỗi và lưu thẳng vào database. Ngoài ra, việc dùng Parallel Stream cho việc parse XML phức tạp cần hết sức cẩn trọng vì các XML Parser truyền thống (như DOM/SAX) không hoàn toàn thread-safe. Spring XML Reader (thường dùng trong Spring Batch) là quá cồng kềnh cho một hàm tiện ích đọc chuỗi XML đơn giản.

Nguy cơ lỗi logic khi AI thực thi: Gây lọt lưới dữ liệu bẩn vào DB. Code sẽ cực kỳ phức tạp một cách vô ích, dễ xảy ra lỗi xung đột luồng (Thread-safety) khi parse XML song song và không giải quyết được bài toán kiểm duyệt biên của hệ thống QuickPay.

💻 MÃ NGUỒN JAVA 17 HOÀN CHỈNH (Do AI giả định thực thi theo Prompt B)
Dưới đây là mã nguồn hoàn chỉnh được triển khai bằng DOM Parser (thư viện tích hợp sẵn của Java), tuân thủ toàn bộ các ràng buộc của phương án B:

Java
package com.quickpay.sync;

import org.w3c.dom.Document;
import org.w3c.dom.Element;
import org.w3c.dom.Node;
import org.w3c.dom.NodeList;
import org.xml.sax.InputSource;
import org.xml.sax.SAXException;

import javax.xml.parsers.DocumentBuilder;
import javax.xml.parsers.DocumentBuilderFactory;
import javax.xml.parsers.ParserConfigurationException;
import java.io.IOException;
import java.io.StringReader;
import java.util.ArrayList;
import java.util.List;

/**
* Ngoại lệ tùy chỉnh cho các giao dịch không hợp lệ về mặt dữ liệu biên.
  */
  class InvalidTransactionException extends RuntimeException {
  public InvalidTransactionException(String message) {
  super(message);
  }
  }

/**
* Định nghĩa TransactionDTO dưới dạng Java record (Java 14+) đảm bảo tính bất biến.
  */
  record TransactionDTO(String id, double amount, String status) {}

/**
* Phân hệ đồng bộ giao dịch cho hệ thống QuickPay.
  */
  public class TransactionSyncService {

  /**
   * Chuyển đổi chuỗi XML giao dịch thành danh sách đối tượng TransactionDTO.
   *
   * @param xmlData Chuỗi XML thô chứa thông tin các giao dịch.
   * @return List<TransactionDTO> Danh sách các giao dịch hợp lệ.
   * @throws InvalidTransactionException Khi dữ liệu biên không hợp lệ (id rỗng hoặc amount <= 0).
     */
     public List<TransactionDTO> parseTransactions(String xmlData) {
     List<TransactionDTO> transactionList = new ArrayList<>();

     // Kiểm tra đầu vào cơ bản
     if (xmlData == null || xmlData.strip().isEmpty()) {
     return transactionList;
     }

     try {
     // Cấu hình DocumentBuilderFactory an toàn
     DocumentBuilderFactory factory = DocumentBuilderFactory.newInstance();

          // Các cấu hình phòng chống tấn công XXE (XML External Entity) - Điểm cộng của Tech Lead
          factory.setFeature("http://apache.org/xml/features/disallow-doctype-decl", true);
          factory.setXIncludeAware(false);
          factory.setExpandEntityReferences(false);

          DocumentBuilder builder = factory.newDocumentBuilder();
          
          // Sử dụng StringReader để đọc chuỗi XML dữ liệu
          Document document = builder.parse(new InputSource(new StringReader(xmlData)));
          document.getDocumentElement().normalize();

          // Lấy tất cả các nút giao dịch (giả định thẻ bao quanh là <transaction> hoặc lấy theo cấu trúc nút con)
          // Ở đây lấy tất cả các tag con của root element, giả định mỗi tag con là một giao dịch
          NodeList nodeList = document.getDocumentElement().getChildNodes();

          for (int i = 0; i < nodeList.getLength(); i++) {
              Node node = nodeList.item(i);

              if (node.getNodeType() == Node.ELEMENT_NODE) {
                  Element element = (Element) node;

                  // Đọc các giá trị từ các thẻ con
                  String id = getTagValue("id", element);
                  String amountStr = getTagValue("amount", element);
                  String status = getTagValue("status", element);

                  // 1. Kiểm duyệt điều kiện biên cho mã giao dịch (id)
                  if (id == null || id.strip().isEmpty()) {
                      throw new InvalidTransactionException("Lỗi dữ liệu biên: Mã giao dịch (id) không được rỗng hoặc null.");
                  }

                  // 2. Kiểm duyệt điều kiện biên cho số tiền (amount)
                  double amount;
                  try {
                      amount = Double.parseDouble(amountStr);
                  } catch (NumberFormatException | NullPointerException e) {
                      throw new InvalidTransactionException("Lỗi dữ liệu biên: Số tiền (amount) không hợp lệ hoặc không phải là số.");
                  }

                  if (amount <= 0) {
                      throw new InvalidTransactionException("Lỗi dữ liệu biên: Số tiền (amount) phải lớn hơn 0. Giá trị nhận được: " + amount);
                  }

                  // Ánh xạ vào TransactionDTO record và thêm vào danh sách
                  transactionList.add(new TransactionDTO(id.trim(), amount, status != null ? status.trim() : ""));
              }
          }

     } catch (ParserConfigurationException e) {
     // Xử lý lỗi cấu hình Parser cấu trúc XML
     System.err.println("Lỗi cấu hình hệ thống phân tích cú pháp XML: " + e.getMessage());
     throw new RuntimeException("Hệ thống QuickPay gặp lỗi cấu hình parsing.", e);

     } catch (SAXException | IOException e) {
     // Xử lý triệt để lỗi XML bị sai định dạng (ví dụ: thiếu thẻ đóng </id>)
     System.err.println("Lỗi cú pháp XML (XML Parsing Error). Chuỗi XML đầu vào bị lỗi định dạng cấu trúc: " + e.getMessage());
     throw new IllegalArgumentException("Chuỗi XML giao dịch không hợp lệ về mặt cú pháp.", e);
     }

     return transactionList;
     }

  /**
   * Hàm tiện ích để lấy giá trị text bên trong một thẻ XML.
     */
     private String getTagValue(String tag, Element element) {
     NodeList nodeList = element.getElementsByTagName(tag);
     if (nodeList != null && nodeList.getLength() > 0) {
     Node node = nodeList.item(0);
     if (node != null && node.hasChildNodes()) {
     return node.getFirstChild().getNodeValue();
     }
     }
     return null;
     }
     }