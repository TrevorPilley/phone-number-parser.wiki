# Phone Number Parser Objects

## PhoneNumber

This is the base type for a phone number and parsing is accessed via the `Parse` or `TryParse` static methods.

`Parse` and `TryParse` will use the default `ParseOptions` but contain overloads for a custom `ParseOptions` instance to be specified if desired.

There are 3 sub classes `GeographicPhoneNumber`, `MobilePhoneNumber` and `NonGeographicPhoneNumber` which each contain additional properties.

## CountryInfo

Contains information about a country.

Property | Description
---      | ---
string CallingCode | The calling code for the country (e.g. +44 for the United Kingdom, +33 for France)
string Continent | The name of the continent the country is part of
bool HasNationalDestinationCodes | Indicates whether the country uses national destination codes (aka area codes)
string Iso3166Code | The ISO3166 Alpha-2 code for the country (e.g. GB for the United Kingdom, FR for France)
string Name | The name of the country
bool SharesCallingCode | Indicates whether the country shares the calling code of another (e.g. Guernsey, Jersey and the Isle of Man share the United Kingdom +44 calling code and, the United States, Canada and others share the +1 calling code)
string? TrunkPrefix | The trunk prefix (if applicable) that the country uses

## ParseOptions

Allows for custom parsing options to be configured, either via the static `Default` property or by instantiating a new instance and customising it.