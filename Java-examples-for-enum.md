### Example #1
```java
public class SqlUtils {

    private static Connection dbConnection = null;

    public enum DatabaseConnData {
        QA_USERS("jdbc:mariadb://pcn-qa-manager-users-rds.anyclipsrv.info/pcn_qa_manager_users", "administrator", "rbe0pl7f9wlxi0gt8xj"),
        QA_DATA("jdbc:mariadb://pcn-qa-manager-data-rds.anyclipsrv.info/pcn_qa_manager_data", "administrator", "rbe0pl7f9wlxi0gt8xj");

        private String url;
        private String userName;
        private String pass;
        DatabaseConnData(String dbUrl, String userName, String pass) {
            this.url = dbUrl;
            this.userName = userName;
            this.pass = pass;
        }
        private String getUrl() { return url; }
        private String getUserName() { return userName; }
        private String getPass() { return pass; }
    }

    public static Connection getDbConnection(DatabaseConnData databaseConnData) {
        if(Objects.isNull(dbConnection)) {
            try {
                dbConnection = DriverManager.getConnection(databaseConnData.getUrl(), databaseConnData.getUserName(), databaseConnData.getPass());
            } catch (SQLException e) {
                e.printStackTrace();
            }
        }
        return dbConnection;
    }
}
```