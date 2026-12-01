# Changelog

Note the first digit of every adapter version corresponds to the major version of the Chartboost Mediation SDK compatible with that adapter. 
Adapters are compatible with any Chartboost Mediation SDK version within that major version.

All official releases can be found on this repository's [releases page](https://github.com/ChartBoost/chartboost-mediation-ios-adapter-bidmachine/releases).

## Table of Contents
- [Mediation 5](#mediation-5)
- [Mediation 4](#mediation-4)

## Mediation 5

### 5.4.0.0.1
- Add `BidMachineAdapterConfiguration.firstPartyDataProvider` to pass BidMachine first-party data (user profile, app and publisher facts), which BidMachine 4.0.0 no longer takes globally.
- This version of the adapter has been certified with BidMachine 4.0.0.

### 5.4.0.0.0
- This version of the adapter has been certified with BidMachine 4.0.0.
- Migrate to the BidMachine 4.0.0 API.
- Deprecate `BidMachineAdapterConfiguration.bidLogging` and `eventLogging`, which no longer have an effect. Use `logging` instead.
- Pass the GPP string to BidMachine.
- Stop passing the TCF and US Privacy strings to BidMachine. BidMachine 4.0.0 reads them from `UserDefaults` itself.

### 5.3.8.0.0
- This version of the adapter has been certified with BidMachine 3.8.0.

### 5.3.7.0.0
- This version of the adapter has been certified with BidMachine 3.7.0.

### 5.3.6.0.0
- This version of the adapter has been certified with BidMachine 3.6.0.

### 5.3.5.0.0
- This version of the adapter has been certified with BidMachine 3.5.0.

### 5.3.4.0.0
- This version of the adapter has been certified with BidMachine 3.4.0.

### 5.3.3.0.0
- This version of the adapter has been certified with BidMachine 3.3.0.

### 5.3.2.0.0
- This version of the adapter has been certified with BidMachine 3.2.0.

### 5.3.1.0.0
- This version of the adapter has been certified with BidMachine 3.1.0.

### 5.3.0.0.0
- This version of the adapter has been certified with BidMachine 3.0.0.

### 5.2.7.0.0
- The minimum deployment target compatible with this adapter is now iOS 13.
- This version of the adapter has been certified with ChartboostMediationSDK 5.0.0.
- This version of the adapter has been certified with BidMachine 2.7.0.

## Mediation 4

### 4.3.0.0.1
The minimum OS version required is now iOS 12.0.
The BidMachine SDK will only serve ads on iOS versions >= 13.
This version of the adapter has been certified with BidMachine 3.0.0.

### 4.3.0.0.0
This version of the adapter has been certified with BidMachine 3.0.0.
The minimum deployment target compatible with this adapter is now iOS 13.

### 4.2.7.0.0
- This version of the adapter has been certified with BidMachine 2.7.0.

### 4.2.6.0.0
- This version of the adapter has been certified with BidMachine 2.6.0.

### 4.2.5.1.0
- This version of the adapter has been certified with BidMachine 2.5.1.

### 4.2.5.0.0
- This version of the adapter has been certified with BidMachine 2.5.0.

### 4.2.4.0.0.2
- Send price info when loading non-programmatic ads.
- This version of the adapter has been certified with BidMachine 2.4.0.0.

### 4.2.4.0.0.1
- Call to fetch bidding token now includes placement format.
- This version of the adapter has been certified with BidMachine 2.4.0.0.

### 4.2.4.0.0.0
- This version of the adapter has been certified with BidMachine 2.4.0.0.
