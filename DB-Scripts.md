CustomerAccount -
SELECT * FROM dipcoin.CustomerAccount where UserId= 4168 and Status= 2;

INSERT INTO `dipcoin`.`CustomerAccount` (`Id`, `UserId`, `UserCardId`, `AccountNumber`, `BankId`, `IFSCCode`, `Status`, `TypeOfMethod`, `IsPrimary`, `IsVerified`, `MaxCoinLimit`, `RegistrationTime`, `IPAddress`, `ClientTransactionId`, `ThresholdAmount`, `DipcoinExpiryTTL`, `DipcoinAutoGenerate`, `HashedLogin`, `HashedAccountNumber`, `RawAccountNumber`, `Login`, `PerMonthLimit`, `TpinEnable`, `TpinLength`, `KycFlag`) VALUES ('3098', '4168', '441023', 'XXXXXXXXX1244', '32', 'HDFC0000501', '2', '10', '1', '0', '99999.00', '1630386071539', '103.58.152.195', 'v3621411978192929219', '0.00', '8760', '1', '8bee9b3a32a73a97e79976c1fd22d3659059f53127ad5f35e241b7016bdf3e4f', 'aff61d93401b6da27416897296914abb6f4c714715937c8a4d234670a678ed86', '1630386071244', '8766428528', '0', '0', '0', '0');


OrderDetail -
SELECT * FROM partner.OrderDetail where OrderState = 2;

INSERT INTO `partner`.`OrderDetail` (`Id`, `PartnerId`, `PartnerReferenceId`, `OrderId`, `SanctionedAmount`, `PaymentMode`, `LenderId`, `OrderValidity`, `OrderState`, `ClientTransactionId`, `Status`, `TransactionDateTime`, `InsertedOn`, `UpdatedOn`) VALUES ('86', '2585', 'M7437730', 'test_uat_0007', '1000.00', '1', '0', '1', '2', 'w1706201912222444', '1', '1586198783000', '1594018283411', '1594018320989');


OrderInvoice -
SELECT * FROM partner.OrderInvoice where PartnerId= 2585;

INSERT INTO `partner`.`OrderInvoice` (`Id`, `OrderDetailId`, `InvoiceNo`, `InvoiceAmount`, `OrderOperation`, `SellerAmount`, `SellerAmountPayable`, `PartnerId`, `PartnerTransactionId`, `InsertedOn`, `UpdatedOn`) VALUES ('66', '109', 'INV_UAT_000031_2', '700.00', '4', '477.00', '400.00', '2585', '108109', '1594136133995', '1594137556322');

SELECT * FROM partner.OrderInvoice where OrderDetailId = 75;

INSERT INTO `partner`.`OrderInvoice` (`Id`, `OrderDetailId`, `InvoiceNo`, `InvoiceAmount`, `OrderOperation`, `SellerAmount`, `SellerAmountPayable`, `PartnerId`, `PartnerTransactionId`, `InsertedOn`) VALUES ('19', '75', '1298', '78.40', '2', '78.40', '0.00', '2417', '0', '1590654182808');



CreditLimit -
SELECT * FROM partner.CreditLimit where PartnerId= 2368;

INSERT INTO `partner`.`CreditLimit` (`Id`, `PartnerId`, `ApplicationId`, `LoanAccountNo`, `PartnerTransactionReferenceId`, `CreditLimit`, `UsedLimit`, `ClientTransactionId`, `RequestTime`, `UpdatedTime`) VALUES ('17', '2368', '32569877', '123005', '8582756593810', '40500.00', '0.00', 'w1706201912225', '1590651923', '1590651923');

SELECT * FROM partner.CreditLimit where PartnerId=  2595;

INSERT INTO `partner`.`CreditLimit` (`Id`, `PartnerId`, `ApplicationId`, `LoanAccountNo`, `PartnerTransactionReferenceId`, `CreditLimit`, `UsedLimit`, `ClientTransactionId`, `RequestTime`, `UpdatedTime`) VALUES ('18', '2595', '32569877', '123005', '8582756593810', '40500.00', '0.00', 'w1706201912225', '1590651923', '1590651923');


PartnerAccount -
SELECT * FROM partner.PartnerAccount where PartnerId= 2595;

INSERT INTO `partner`.`PartnerAccount` (`Id`, `PartnerId`, `ParentPartnerId`, `AccountType`, `Code`, `AccountNumber`, `Status`, `AccountHolderName`, `IsPrimaryAccount`, `IFSCCode`, `AmountBalance`, `AmountOnHold`, `AmountToRefund`, `AmountNonReconciled`, `AmountPenalty`, `AmountSettlement`, `SettlementCycle`, `SettlementDate`) VALUES ('2357', '2595', '2595', '1', '711', '765432109777', '1', 'TexValley - Settlement Ac', '1', 'MAHB0000471', '0.00', '0.00', '0.00', '0.00', '0.00', '0.00', '1', '1615920098000');


Merchant -
SELECT * FROM dipcoin.Merchant where id = 3147;

INSERT INTO `dipcoin`.`Merchant` (`Id`, `Type`, `Name`, `Status`, `URL`, `YearofEstablishment`, `BusinessType`, `BusinessCategory`, `ApplySetUpFee`, `SetupFeeAmount`, `ApplyAMCFee`, `AMCFeeAmount`, `ApplyPerTranFee`, `PerTranFeeAmount`, `MobileAppActivation`, `SMSAlertActivation`, `EmailAlertActivation`, `MultiUserAccess`, `NumberOfUsers`, `FeeChargeMethod`, `BusinessSegment`, `SettlementCycle`, `SettlementType`, `ChannelType`, `ClientTransactionId`, `NumOfEmp`, `ReferenceId`, `ParentMerchantId`, `PartnerType`, `CustomReportUI`, `FilePropertiesType`) VALUES ('3147', '0', 'Osta', '4', 'https://ostaapp.com', '0', '-1', '0', '0', '0.00', '0', '0.00', '0', '0.00', '0', '0', '0', '0', '0', '0', '-1', '0', '0', '0', 'w05072021947940', '0', 'M7725799', '0', '-1', '-1', '0');


OrderInvoice-
SELECT * FROM partner.OrderInvoice where PartnerId = 2579;

INSERT INTO `partner`.`OrderInvoice` (`Id`, `OrderDetailId`, `InvoiceNo`, `InvoiceAmount`, `OrderOperation`, `SellerAmount`, `SellerAmountPayable`, `PartnerId`, `PartnerTransactionId`, `InsertedOn`, `UpdatedOn`) VALUES ('80', '114', 'INVOICENEW99', '8000.00', '3', '8000.00', '5000.00', '2579', '108830', '1596017117869', '1596017174003');


Partner -
SELECT * FROM partner.Partner where Id = 2579;

INSERT INTO `partner`.`Partner` (`Id`, `SubPartnerId`, `ReferenceId`, `Name`, `Type`, `ParentPartnerId`, `Status`, `Email`, `Phone`, `ClientTransactionId`, `ApplyFeeMethod`, `UpdateTime`, `Logo`, `ChargesMethod`, `FilePropertiesType`) VALUES ('2579', 'M8278134', 'M8278134', 'SOCIETY-APP', '0', '-1', '1', 'societyapp@ostaapp.com', '8928974157', '2312121', '1', '2121212121', 'urbannest_logo', '3', '1');

SELECT * FROM partner.Partner WHERE type = 1 and status = 1 and ParentPartnerId = 2595

INSERT INTO `partner`.`Partner` (`Id`, `SubPartnerId`, `ReferenceId`, `Name`, `Type`, `ParentPartnerId`, `Status`, `Email`, `Phone`, `ClientTransactionId`, `ApplyFeeMethod`, `ChargesMethod`, `FilePropertiesType`) VALUES ('2649', 'TEX003098000070', 'M6916712', 'divyautale selleroauthregis', '1', '2595', '1', '33443348970@gmail.com', '3344334456', 'w1706201912228', '1', '2', '1');
