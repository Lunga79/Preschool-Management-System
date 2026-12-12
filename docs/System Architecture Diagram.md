
flowchart TB
    subgraph USERS["SYSTEM USERS"]
        V["Website Visitor"]
        P["Parent / Guardian"]
        J["Employment Applicant"]
        A["Administrator"]
    end

    B["WEB BROWSER<br/>Public Website Interface<br/>Administrator Interface<br/>HTML5 and CSS3"]

    subgraph SERVER["WEB APPLICATION SERVER - XAMPP"]
        AP["Apache HTTP Server"]

        subgraph APP["PHP APPLICATION"]
            PHP["Application Processing"]

            MOD["Website Information Management<br/>Enrolment Application Processing<br/>Job Application Processing<br/>Gallery Management<br/>Calendar Management<br/>Vacancy Management<br/>Administrator Authentication<br/>Email Notification Processing"]

            PH["PHPMailer Library"]
        end
    end

    DB[("MySQL Database<br/><br/>admin<br/>applications<br/>job_applications<br/>jobs<br/>gallery<br/>calendar<br/>pages")]

    FS[("LOCAL FILE STORAGE<br/><br/>uploads/<br/>Gallery images and admission receipts<br/><br/>job_uploads/<br/>CVs, identification documents<br/>and academic certificates")]

    subgraph EMAIL["EXTERNAL EMAIL SERVICE"]
        SMTP["Gmail SMTP Server"]
    end

    V --> B
    P --> B
    J --> B
    A --> B

    B -->|"HTTP requests"| AP
    AP -->|"Executes PHP scripts"| PHP
    PHP --- MOD

    PHP <-->|"Read and write data"| DB
    PHP <-->|"Save and retrieve files"| FS
    PHP -->|"Email requests"| PH
    PH -->|"SMTP connection"| SMTP

    SMTP -->|"Email notifications"| A
    SMTP -->|"Enrolment acknowledgement"| P
    SMTP -->|"Job application acknowledgement"| J
