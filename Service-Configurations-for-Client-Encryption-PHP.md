## Table of Contents
- [Overview](#overview)
- [Configurations](#configurations)
    - [MDES Token Connect](#mdes-token-connect)
    - [MDES Digital Enablement API](#mdes-digital-enablement-api)
    - [Installment APIs](#installment-apis)
    - [Payment Account Management](#payment-account-management)
    - [Payment Account Reference Inquiry](#payment-account-reference-inquiry)
    - [Mastercard QR for Merchant Aggregators](#mastercard-qr-for-merchant-aggregators)
    - [Mastercard Directory Services](#mastercard-directory-services)
    - [Buyer Payment Agent](#buyer-payment-agent)
    - [Supplier Payment Agent](#supplier-payment-agent)

## Overview <a name="overview"></a>
Predefined service configurations for the [PHP client encryption](https://github.com/Mastercard/client-encryption-php) library.

## Configurations <a name="configurations"></a>

### MDES Token Connect <a name="mdes-token-connect"></a>

```php
$config = FieldLevelEncryptionConfigBuilder::aFieldLevelEncryptionConfig()
    ->withEncryptionPath('$.pushFundingAccount.encryptedPayload.encryptedData', '$.pushFundingAccount.encryptedPayload')
    ->withEncryptionCertificate($encryptionCertificate)
    ->withOaepPaddingDigestAlgorithm('SHA-512')
    ->withEncryptedValueFieldName('encryptedData')
    ->withEncryptedKeyFieldName('encryptedKey')
    ->withIvFieldName('iv')
    ->withOaepPaddingDigestAlgorithmFieldName('oaepHashingAlgorithm')
    ->withEncryptionCertificateFingerprintFieldName('publicKeyFingerprint')
    ->withFieldValueEncoding(FieldValueEncoding::HEX)
    ->build();
```

### MDES Digital Enablement API <a name="mdes-digital-enablement-api"></a>

```php
$config = FieldLevelEncryptionConfigBuilder::aFieldLevelEncryptionConfig()
    ->withEncryptionPath('$.cardInfo.encryptedData', '$.cardInfo') // Before version 1.2.9
    ->withEncryptionPath('$.fundingAccountInfo.encryptedPayload.encryptedData', '$.fundingAccountInfo.encryptedPayload')
    ->withEncryptionPath('$.encryptedPayload.encryptedData', '$.encryptedPayload')
    ->withDecryptionPath('$.tokenDetail', '$.tokenDetail.encryptedData')
    ->withDecryptionPath('$.encryptedPayload', '$.encryptedPayload.encryptedData')
    ->withEncryptionCertificate($encryptionCertificate)
    ->withDecryptionKey($decryptionKey)
    ->withOaepPaddingDigestAlgorithm('SHA-512')
    ->withEncryptedValueFieldName('encryptedData')
    ->withEncryptedKeyFieldName('encryptedKey')
    ->withIvFieldName('iv')
    ->withOaepPaddingDigestAlgorithmFieldName('oaepHashingAlgorithm')
    ->withEncryptionCertificateFingerprintFieldName('publicKeyFingerprint')
    ->withFieldValueEncoding(FieldValueEncoding::HEX)
    ->build();
```

### Installment APIs <a name="installment-apis"></a>

```php
$config = FieldLevelEncryptionConfigBuilder::aFieldLevelEncryptionConfig()
    ->withEncryptionPath('$.calculatorReqData.primaryAccountNumber', '$.calculatorReqData')
    ->withEncryptionPath('$.configReqData.primaryAccountNumber', '$.configReqData')
    ->withEncryptionPath('$.processInstallmentReqData.primaryAccountNumber', '$.processInstallmentReqData')
    ->withEncryptionPath('$.receiveIssuerApprReqData.primaryAccountNumber', '$.receiveIssuerApprReqData')
    ->withEncryptionCertificate($encryptionCertificate)
    ->withOaepPaddingDigestAlgorithm('SHA-256')
    ->withEncryptedValueFieldName('primaryAccountNumber')
    ->withEncryptedKeyFieldName('wrappedKey')
    ->withIvFieldName('iv')
    ->withFieldValueEncoding(FieldValueEncoding::BASE64)
    ->build();
```

### Payment Account Management <a name="payment-account-management"></a>

```php
$config = FieldLevelEncryptionConfigBuilder::aFieldLevelEncryptionConfig()
    ->withEncryptionPath('$.encryptedPayload.encryptedData', '$.encryptedPayload')
    ->withDecryptionPath('$.encryptedPayload', '$.encryptedPayload.encryptedData')
    ->withEncryptionCertificate($encryptionCertificate)
    ->withDecryptionKey($decryptionKey)
    ->withOaepPaddingDigestAlgorithm('SHA-512')
    ->withEncryptedValueFieldName('encryptedData')
    ->withEncryptedKeyFieldName('encryptedKey')
    ->withIvFieldName('iv')
    ->withOaepPaddingDigestAlgorithmFieldName('oaepHashingAlgorithm')
    ->withEncryptionCertificateFingerprintFieldName('publicKeyFingerprint')
    ->withFieldValueEncoding(FieldValueEncoding::HEX)
    ->build();
```

### Payment Account Reference Inquiry <a name="payment-account-reference-inquiry"></a>

```php
$config = FieldLevelEncryptionConfigBuilder::aFieldLevelEncryptionConfig()
    ->withEncryptionPath('$.encryptedPayload.encryptedData', '$.encryptedPayload')
    ->withDecryptionPath('$.encryptedPayload', '$.encryptedPayload.encryptedData')
    ->withEncryptionCertificate($encryptionCertificate)
    ->withDecryptionKey($decryptionKey)
    ->withOaepPaddingDigestAlgorithm('SHA-512')
    ->withEncryptedValueFieldName('encryptedData')
    ->withEncryptedKeyFieldName('encryptedKey')
    ->withIvFieldName('iv')
    ->withOaepPaddingDigestAlgorithmFieldName('oaepHashingAlgorithm')
    ->withEncryptionCertificateFingerprintFieldName('publicKeyFingerprint')
    ->withFieldValueEncoding(FieldValueEncoding::HEX)
    ->build();
```

### Mastercard QR for Merchant Aggregators <a name="mastercard-qr-for-merchant-aggregators"></a>

```php
$config = FieldLevelEncryptionConfigBuilder::aFieldLevelEncryptionConfig()
    ->withDecryptionPath('$', '$.items')
    ->withDecryptionKey($decryptionKey)
    ->withOaepPaddingDigestAlgorithm('SHA-512')
    ->withEncryptedValueFieldName('items')
    ->withEncryptedKeyFieldName('encryptedKey')
    ->withIvFieldName('iv')
    ->withOaepPaddingDigestAlgorithmFieldName('oaepHashingAlgorithm')
    ->withFieldValueEncoding(FieldValueEncoding::BASE64)
    ->build();
```

### Mastercard Directory Services <a name="mastercard-directory-services"></a>

```php
$config = FieldLevelEncryptionConfigBuilder::aFieldLevelEncryptionConfig()
    ->withEncryptionPath('$', '$.encrypted_payload')
    ->withDecryptionPath('$.encrypted_payload', '$')
    ->withEncryptionCertificate($encryptionCertificate)
    ->withDecryptionKey($decryptionKey)
    ->withOaepPaddingDigestAlgorithm('SHA-256')
    ->withEncryptedValueFieldName('data')
    ->withEncryptedKeyHeaderName('x-encrypted-key')
    ->withIvHeaderName('x-iv')
    ->withOaepPaddingDigestAlgorithmHeaderName('x-oaep-hashing-algorithm')
    ->withEncryptionKeyFingerprintHeaderName('x-public-key-fingerprint')
    ->withFieldValueEncoding(FieldValueEncoding::BASE64)
    ->build();
```

### Buyer Payment Agent <a name="buyer-payment-agent"></a>

```php
$config = FieldLevelEncryptionConfigBuilder::aFieldLevelEncryptionConfig()
    ->withEncryptionCertificate($encryptionCertificate) 
    ->withDecryptionKey($decryptionKey) 
    ->withEncryptionPath('$.card', '$.encryptedCard') 
    ->withDecryptionPath('$.encryptedCard', '$.card') 
    ->withOaepPaddingDigestAlgorithm('SHA-256') 
    ->withEncryptedValueFieldName('encryptedValue') 
    ->withEncryptedKeyFieldName('encryptedKey')
    ->withIvFieldName('iv') 
    ->withOaepPaddingDigestAlgorithmFieldName('oaepPaddingDigestAlgorithm')
    ->withEncryptionKeyFingerprintFieldName('publicKeyFingerprint')
    ->withFieldValueEncoding(FieldValueEncoding::BASE64) 
    ->build();
```

### Supplier Payment Agent <a name="supplier-payment-agent"></a>

```php
$config = FieldLevelEncryptionConfigBuilder::aFieldLevelEncryptionConfig()
    ->withDecryptionKey($decryptionKey)
    ->withDecryptionPath('$.encryptedCard', '$.card')
    ->withOaepPaddingDigestAlgorithm('SHA-256')
    ->withEncryptedValueFieldName('encryptedValue')
    ->withEncryptedKeyFieldName('encryptedKey')
    ->withIvFieldName('iv')
    ->withOaepPaddingDigestAlgorithmFieldName('oaepPaddingDigestAlgorithm')
    ->withEncryptionKeyFingerprintFieldName('publicKeyFingerprint')
    ->withFieldValueEncoding(FieldValueEncoding::BASE64)
    ->build();
```
