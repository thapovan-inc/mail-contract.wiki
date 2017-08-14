A simple request/response model to send mail to a recipent.

    service SimpleMailService {
       rpc sendMail (SimpleMailRequest) returns (Response);
    }