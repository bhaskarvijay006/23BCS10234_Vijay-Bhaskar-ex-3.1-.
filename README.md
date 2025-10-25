# 23BCS10234_Vijay-Bhaskar-ex-3.1-.

────────────────────────────────────────────────────────
📌 DATABASE SCRIPT (MySQL)
────────────────────────────────────────────────────────
CREATE DATABASE pbljdb;
USE pbljdb;

CREATE TABLE users (
  id INT PRIMARY KEY AUTO_INCREMENT,
  username VARCHAR(50),
  password VARCHAR(50)
);

INSERT INTO users(username, password)
VALUES ('admin', '12345');
────────────────────────────────────────────────────────


────────────────────────────────────────────────────────
📌 login.jsp
────────────────────────────────────────────────────────
<!DOCTYPE html>
<html>
<head><title>Login</title></head>
<body>
<h2>User Login</h2>
<form action="LoginServlet" method="post">
  Username: <input type="text" name="username" required><br><br>
  Password: <input type="password" name="password" required><br><br>
  <input type="submit" value="Login">
</form>
</body>
</html>
────────────────────────────────────────────────────────


────────────────────────────────────────────────────────
📌 LoginServlet.java
────────────────────────────────────────────────────────
import java.io.*;
import javax.servlet.*;
import javax.servlet.http.*;
import java.sql.*;

public class LoginServlet extends HttpServlet {
  protected void doPost(HttpServletRequest req, HttpServletResponse res)
  throws ServletException, IOException {

    String uname = req.getParameter("username");
    String pass = req.getParameter("password");

    try {
      Class.forName("com.mysql.cj.jdbc.Driver");
      Connection con = DriverManager.getConnection(
        "jdbc:mysql://localhost:3306/pbljdb",
        "root", 
        "yourpassword"
      );

      PreparedStatement ps = con.prepareStatement(
        "SELECT * FROM users WHERE username=? AND password=?"
      );
      ps.setString(1, uname);
      ps.setString(2, pass);

      ResultSet rs = ps.executeQuery();

      if (rs.next()) {
        req.setAttribute("username", uname);
        RequestDispatcher rd = req.getRequestDispatcher("success.jsp");
        rd.forward(req, res);
      } else {
        RequestDispatcher rd = req.getRequestDispatcher("error.jsp");
        rd.forward(req, res);
      }

      con.close();
    } catch (Exception e) {
      e.printStackTrace();
    }
  }
}
────────────────────────────────────────────────────────


────────────────────────────────────────────────────────
📌 success.jsp
────────────────────────────────────────────────────────
<h2>Login Successful ✅</h2>
<p>Welcome, ${username}!</p>
<a href="login.jsp">Logout</a>
────────────────────────────────────────────────────────


────────────────────────────────────────────────────────
📌 error.jsp
────────────────────────────────────────────────────────
<h2>Login Failed ❌</h2>
<p>Invalid username or password!</p>
<a href="login.jsp">Try Again</a>
────────────────────────────────────────────────────────


────────────────────────────────────────────────────────
📌 web.xml
────────────────────────────────────────────────────────
<web-app>
  <servlet>
    <servlet-name>LoginServlet</servlet-name>
    <servlet-class>LoginServlet</servlet-class>
  </servlet>
  <servlet-mapping>
    <servlet-name>LoginServlet</servlet-name>
    <url-pattern>/LoginServlet</url-pattern>
  </servlet-mapping>
</web-app>
────────────────────────────────────────────────────────
