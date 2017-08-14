A simple request/response model to send mail to a recipent.

Defines 1 method called `sendMail` which can be invoked to synchronously or asynchronously send an email to the recipient.

    service SimpleMailService {
       rpc sendMail (SimpleMailRequest) returns (Response);
    }