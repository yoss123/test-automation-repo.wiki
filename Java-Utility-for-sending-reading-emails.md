Add the next dependency to pom.xml
````XML
<dependency>
     <groupId>com.sun.mail</groupId>
     <artifactId>javax.mail</artifactId>
     <version>1.6.2</version>
</dependency>
````

````java
import org.junit.Assert;
import org.junit.Test;
import org.junit.jupiter.api.DisplayName;

import javax.mail.*;
import javax.mail.internet.InternetAddress;
import javax.mail.internet.MimeBodyPart;
import javax.mail.internet.MimeMessage;
import javax.mail.internet.MimeMultipart;
import java.io.File;
import java.io.IOException;
import java.sql.Timestamp;
import java.text.SimpleDateFormat;
import java.util.*;
import java.util.function.Predicate;

/**
 * Important note !!!
 * For this code to work with your Google account you need to:
 * 1. Turn off 2-step verification -> https://myaccount.google.com/signinoptions/two-step-verification
 * 2. turn on "Less secure app access" -> https://myaccount.google.com/lesssecureapps
 */

/**
 * SMTP – Simple Mail Transfer Protocol is used for sending e-mails.
 * POP3 – Post Office Protocol is used to receive e-mails. It provides one to one mapping for users and mailboxes, which is one mailbox for one user.
 * IMAP – Internet Message Access Protocol is also used to receive e-mails. It supports multiple mailboxes for a single user.
 */

public class MailUtil {

    public static Session getSession2sendEmail(String userName, String password) {
        Properties prop = new Properties();
        prop.put("mail.smtp.host", "smtp.gmail.com");
        prop.put("mail.smtp.port", "587");
        prop.put("mail.smtp.auth", "true");
        prop.put("mail.smtp.starttls.enable", "true"); // Transport Layer Security (TLS)
        return Session.getInstance(prop,
                new javax.mail.Authenticator() {
                    protected PasswordAuthentication getPasswordAuthentication() {
                        return new PasswordAuthentication(userName, password);
                    }
                });
    }

    public static boolean sendMessage(Session mailSession, String mailSentFromAddress, String mailRecipientslist, String mailSubject, String mailMessage) {
        return sendMessage(mailSession, mailSentFromAddress, mailRecipientslist, mailSubject, mailMessage, null);
    }

    public static boolean sendMessage(Session mailSession, String mailSentFromAddress, String mailRecipientslist, String mailSubject, String mailMessage, File file2attach) {
        try {

            Message message = new MimeMessage(mailSession);
            message.setFrom(new InternetAddress(mailSentFromAddress));
            message.setRecipients(Message.RecipientType.TO, InternetAddress.parse(mailRecipientslist));
            message.setSubject(mailSubject);

//            String htmlMessage = "This is my <b style='color:red;'>bold-red email</b> using JavaMailer";
            MimeBodyPart mimeBodyPart = new MimeBodyPart();
            mimeBodyPart.setContent(mailMessage, "text/html; charset=utf-8");
            Multipart multipart = new MimeMultipart();
            multipart.addBodyPart(mimeBodyPart);
            message.setContent(multipart);
            // Alternatively you can set the email content with the next line:
            // message.setText(mailMessage);

            if(Objects.nonNull(file2attach)) {
                MimeBodyPart attachmentBodyPart = new MimeBodyPart();
                attachmentBodyPart.attachFile(file2attach);
                multipart.addBodyPart(attachmentBodyPart);
            }

            Transport.send(message);
            return true;
        } catch (MessagingException | IOException e) {
            e.printStackTrace();
            return false;
        }
    }

    public static Session getSession2readEmails() {
        Properties prop = new Properties();
        prop.put("mail.pop3.host", "pop.gmail.com");
        prop.put("mail.pop3.port", "995");
        prop.put("mail.pop3.starttls.enable", "true");
        return Session.getDefaultInstance(prop);
    }

    private static void printEmailMessage(Message message) {
        try {
            System.out.println("----------------------------------------");
            System.out.println("Email subject: " + message.getSubject());
            System.out.println("Sender: " + message.getFrom()[0]);
            System.out.println("Content: " + message.getContent().toString());
        } catch(MessagingException | IOException e) {
            e.printStackTrace();
        }
    }

    public static boolean isExpectedEmailInInbox(String userName, String password, Predicate predicate, long timeoutInSeconds) {
        SimpleDateFormat simpleDateFormat = new SimpleDateFormat("dd/MM/yyyy hh:mm:ss");
        Timestamp timeoutInTimestamp = Timestamp.from(new Timestamp(System.currentTimeMillis()).toInstant().plusSeconds(timeoutInSeconds));
        System.out.println("Current time is "+simpleDateFormat.format(new Date())+" while timeout to recieve expected email is "+simpleDateFormat.format(new Date(timeoutInTimestamp.getTime())));

        while(System.currentTimeMillis() < timeoutInTimestamp.getTime()) {
            if(isExpectedEmailInInbox(userName, password, predicate)) return true;
            else {
                System.out.println("Email wasn't found in Inbox. Trying until timeout");
            }
        }
        return false;
    }

    public static boolean isExpectedEmailInInbox(String userName, String password, Predicate predicate) {
        Session mailSession = null;
        Store store = null;
        Folder inbox = null;

        try {
            mailSession = getSession2readEmails();
            store = mailSession.getStore("pop3s");
            store.connect("pop.gmail.com", userName, password);
            inbox = store.getFolder("INBOX");
            inbox.open(Folder.READ_ONLY);
            Message[] messages = inbox.getMessages();
            return Arrays.stream(messages).anyMatch(predicate);
        } catch (MessagingException e) {
            e.printStackTrace();
            return false;
        } finally {
            try {
                if (Objects.nonNull(inbox)) inbox.close(false);
                if(Objects.nonNull(store)) store.close();
            } catch(MessagingException e) {
                e.printStackTrace();
            }

        }
    }

    @Test
    @DisplayName("Test send & recieve email")
    public void testSendAndRecieveEmail() {


        String testUserEmail = "qatlvprod@gmail.com";
        String testUserEmailPassword = "1qaz@wsx12";
//        SimpleDateFormat simpleDateFormat = new SimpleDateFormat("dd/MM/yyy hh:mm:ss");
//        String mailSubject = "Test send & recieve email on "+simpleDateFormat.format(new Date());
//        String sentFromAddress = "qatlvprod@gmail.com";
//
//        Session session2sendEmail = MailUtil.getSession2sendEmail(testUserEmail, testUserEmailPassword);
//        sendMessage(session2sendEmail, sentFromAddress,
//                "qatlvprod@gmail.com",
//                mailSubject,
//                "<b style='color:blue;'>Dear recipient,</b><br><br> "
//                        +"This is a <b>TEST</b> email to test SEND & RECIEVE emails via JAVA API<br><br>"
//                        +"Thanks<br><br>"
//                        +"Tester");

        String mailSubject = "qatlvprod contributor2 mentioned you in a comment on Vitaliy Manskiy's Personal Meeting Room (Thu Jan 27 2022 14:46:25 IST +0200)";
        System.out.println("Email with subject '"+mailSubject+"' was sent. Now testing if its arrived to Inbox...");

        Predicate<Message> predicate = new Predicate<Message>() {
            public boolean test(Message message) {
                try {
                    if(message.getSubject().equals(mailSubject)) {
                        System.out.println("Email with subject '"+mailSubject+"' was found in Inbox.");
                        System.out.println("Email content:");
                        System.out.println(getTextFromMessage(message));
                        return true;
                    } else {
                        return false;
                    }
                } catch (MessagingException | IOException e) {
                    e.printStackTrace();
                    return false;
                }
            }
        };

        Assert.assertTrue("Sent email wasn't found in Inbox",
                isExpectedEmailInInbox(testUserEmail, testUserEmailPassword, predicate, 120));
    }

    public static String getTextFromMessage(Message message) throws MessagingException, IOException {
        if(message.isMimeType("text/plain") || message.isMimeType("text/html")) {
            return message.getContent().toString();
        } else if (message.isMimeType("multipart/*")) {
            MimeMultipart mimeMultipart = (MimeMultipart) message.getContent();
            return getTextFromMimeMultipart(mimeMultipart);
        } else {
            System.out.println("Error -> Unknown MimeType");
            return null;
        }
    }

    private static String getTextFromMimeMultipart(
            MimeMultipart mimeMultipart)  throws MessagingException, IOException{
        String result = "";
        int mimeMultipartCount = mimeMultipart.getCount();
        for (int counter = 0; counter < mimeMultipartCount; counter++) {
            BodyPart bodyPart = mimeMultipart.getBodyPart(counter);
            if (bodyPart.isMimeType("text/plain")) {
                result = result + "\n" + bodyPart.getContent();
                break; // without break same text appears twice in my tests
            } else if (bodyPart.isMimeType("text/html")) {
                String html = (String) bodyPart.getContent();
//                String htmlContent = new MimeMessageParser().parse().getHtmlContent();
//                result = result + "\n" + org.jsoup.Jsoup.parse(html).text();
            } else if (bodyPart.getContent() instanceof MimeMultipart){
                result = result + getTextFromMimeMultipart((MimeMultipart)bodyPart.getContent());
            }
        }
        return result;
    }
}

````