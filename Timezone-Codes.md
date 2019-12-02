You can ask any nxtp server to give you the time in your current location. The time you receive will automatically be adjusted for your timezone, including any daylight savings time currently in effect.

In order to do this, you must send a timezone code in the `-z` parameter. For example:

`.nxtp time.nxtel.org:12300 -z=RomanceStandardTime`

will give you the current local time in Madrid, Spain. If you omit the `-z` parameter, you will automatically get UK local time, including any daylight savings currently in effect. This has the same effect as specifying `-z=GMTStandardTime`.

Please use the list of global timezones below to determine which timezone **Code** (in the first column) to use.

| Code                             | Timezone                                                      | Daylight Savings Time? |
| -------------------------------- | ------------------------------------------------------------- |:----------------------:|
| **DatelineStandardTime**         | (UTC-12:00) International Date Line West                      | No                     |
| **UTC-11**                       | (UTC-11:00) Coordinated Universal Time-11                     | No                     |
| **AleutianStandardTime**         | (UTC-10:00) Aleutian Islands                                  | Yes                    |
| **HawaiianStandardTime**         | (UTC-10:00) Hawaii                                            | No                     |
| **MarquesasStandardTime**        | (UTC-09:30) Marquesas Islands                                 | No                     |
| **AlaskanStandardTime**          | (UTC-09:00) Alaska                                            | Yes                    |
| **UTC-09**                       | (UTC-09:00) Coordinated Universal Time-09                     | No                     |
| **PacificStandardTime(Mexico)**  | (UTC-08:00) Baja California                                   | Yes                    |
| **UTC-08**                       | (UTC-08:00) Coordinated Universal Time-08                     | No                     |
| **PacificStandardTime**          | (UTC-08:00) Pacific Time (US & Canada)                        | Yes                    |
| **USMountainStandardTime**       | (UTC-07:00) Arizona                                           | No                     |
| **MountainStandardTime(Mexico)** | (UTC-07:00) Chihuahua, La Paz, Mazatlan                       | Yes                    |
| **MountainStandardTime**         | (UTC-07:00) Mountain Time (US & Canada)                       | Yes                    |
| **CentralAmericaStandardTime**   | (UTC-06:00) Central America                                   | No                     |
| **CentralStandardTime**          | (UTC-06:00) Central Time (US & Canada)                        | Yes                    |
| **EasterIslandStandardTime**     | (UTC-06:00) Easter Island                                     | Yes                    |
| **CentralStandardTime(Mexico)**  | (UTC-06:00) Guadalajara, Mexico City, Monterrey               | Yes                    |
| **CanadaCentralStandardTime**    | (UTC-06:00) Saskatchewan                                      | No                     |
| **SAPacificStandardTime**        | (UTC-05:00) Bogota, Lima, Quito, Rio Branco                   | No                     |
| **EasternStandardTime(Mexico)**  | (UTC-05:00) Chetumal                                          | Yes                    |
| **EasternStandardTime**          | (UTC-05:00) Eastern Time (US & Canada)                        | Yes                    |
| **HaitiStandardTime**            | (UTC-05:00) Haiti                                             | Yes                    |
| **CubaStandardTime**             | (UTC-05:00) Havana                                            | Yes                    |
| **USEasternStandardTime**        | (UTC-05:00) Indiana (East)                                    | Yes                    |
| **TurksAndCaicosStandardTime**   | (UTC-05:00) Turks and Caicos                                  | Yes                    |
| **ParaguayStandardTime**         | (UTC-04:00) Asuncion                                          | Yes                    |
| **AtlanticStandardTime**         | (UTC-04:00) Atlantic Time (Canada)                            | Yes                    |
| **VenezuelaStandardTime**        | (UTC-04:00) Caracas                                           | Yes                    |
| **CentralBrazilianStandardTime** | (UTC-04:00) Cuiaba                                            | Yes                    |
| **SAWesternStandardTime**        | (UTC-04:00) Georgetown, La Paz, Manaus, San Juan              | No                     |
| **PacificSAStandardTime**        | (UTC-04:00) Santiago                                          | Yes                    |
| **NewfoundlandStandardTime**     | (UTC-03:30) Newfoundland                                      | Yes                    |
| **TocantinsStandardTime**        | (UTC-03:00) Araguaina                                         | Yes                    |
| **E.SouthAmericaStandardTime**   | (UTC-03:00) Brasilia                                          | Yes                    |
| **SAEasternStandardTime**        | (UTC-03:00) Cayenne, Fortaleza                                | No                     |
| **ArgentinaStandardTime**        | (UTC-03:00) City of Buenos Aires                              | Yes                    |
| **GreenlandStandardTime**        | (UTC-03:00) Greenland                                         | Yes                    |
| **MontevideoStandardTime**       | (UTC-03:00) Montevideo                                        | Yes                    |
| **MagallanesStandardTime**       | (UTC-03:00) Punta Arenas                                      | Yes                    |
| **SaintPierreStandardTime**      | (UTC-03:00) Saint Pierre and Miquelon                         | Yes                    |
| **BahiaStandardTime**            | (UTC-03:00) Salvador                                          | Yes                    |
| **UTC-02**                       | (UTC-02:00) Coordinated Universal Time-02                     | No                     |
| **Mid-AtlanticStandardTime**     | (UTC-02:00) Mid-Atlantic - Old                                | Yes                    |
| **AzoresStandardTime**           | (UTC-01:00) Azores                                            | Yes                    |
| **CapeVerdeStandardTime**        | (UTC-01:00) Cabo Verde Is.                                    | No                     |
| **UTC**                          | (UTC) Coordinated Universal Time                              | No                     |
| **GMTStandardTime**              | (UTC+00:00) Dublin, Edinburgh, Lisbon, London                 | Yes                    |
| **GreenwichStandardTime**        | (UTC+00:00) Monrovia, Reykjavik                               | No                     |
| **W.EuropeStandardTime**         | (UTC+01:00) Amsterdam, Berlin, Bern, Rome, Stockholm, Vienna  | Yes                    |
| **CentralEuropeStandardTime**    | (UTC+01:00) Belgrade, Bratislava, Budapest, Ljubljana, Prague | Yes                    |
| **RomanceStandardTime**          | (UTC+01:00) Brussels, Copenhagen, Madrid, Paris               | Yes                    |
| **MoroccoStandardTime**          | (UTC+01:00) Casablanca                                        | Yes                    |
| **SaoTomeStandardTime**          | (UTC+01:00) Sao Tome                                          | Yes                    |
| **CentralEuropeanStandardTime**  | (UTC+01:00) Sarajevo, Skopje, Warsaw, Zagreb                  | Yes                    |
| **W.CentralAfricaStandardTime**  | (UTC+01:00) West Central Africa                               | No                     |
| **JordanStandardTime**           | (UTC+02:00) Amman                                             | Yes                    |
| **GTBStandardTime**              | (UTC+02:00) Athens, Bucharest                                 | Yes                    |
| **MiddleEastStandardTime**       | (UTC+02:00) Beirut                                            | Yes                    |
| **EgyptStandardTime**            | (UTC+02:00) Cairo                                             | Yes                    |
| **E.EuropeStandardTime**         | (UTC+02:00) Chisinau                                          | Yes                    |
| **SyriaStandardTime**            | (UTC+02:00) Damascus                                          | Yes                    |
| **WestBankStandardTime**         | (UTC+02:00) Gaza, Hebron                                      | Yes                    |
| **SouthAfricaStandardTime**      | (UTC+02:00) Harare, Pretoria                                  | No                     |
| **FLEStandardTime**              | (UTC+02:00) Helsinki, Kyiv, Riga, Sofia, Tallinn, Vilnius     | Yes                    |
| **IsraelStandardTime**           | (UTC+02:00) Jerusalem                                         | Yes                    |
| **KaliningradStandardTime**      | (UTC+02:00) Kaliningrad                                       | Yes                    |
| **SudanStandardTime**            | (UTC+02:00) Khartoum                                          | Yes                    |
| **LibyaStandardTime**            | (UTC+02:00) Tripoli                                           | Yes                    |
| **NamibiaStandardTime**          | (UTC+02:00) Windhoek                                          | Yes                    |
| **ArabicStandardTime**           | (UTC+03:00) Baghdad                                           | Yes                    |
| **TurkeyStandardTime**           | (UTC+03:00) Istanbul                                          | Yes                    |
| **ArabStandardTime**             | (UTC+03:00) Kuwait, Riyadh                                    | No                     |
| **BelarusStandardTime**          | (UTC+03:00) Minsk                                             | Yes                    |
| **RussianStandardTime**          | (UTC+03:00) Moscow, St. Petersburg                            | Yes                    |
| **E.AfricaStandardTime**         | (UTC+03:00) Nairobi                                           | No                     |
| **IranStandardTime**             | (UTC+03:30) Tehran                                            | Yes                    |
| **ArabianStandardTime**          | (UTC+04:00) Abu Dhabi, Muscat                                 | No                     |
| **AstrakhanStandardTime**        | (UTC+04:00) Astrakhan, Ulyanovsk                              | Yes                    |
| **AzerbaijanStandardTime**       | (UTC+04:00) Baku                                              | Yes                    |
| **RussiaTimeZone3**              | (UTC+04:00) Izhevsk, Samara                                   | Yes                    |
| **MauritiusStandardTime**        | (UTC+04:00) Port Louis                                        | Yes                    |
| **SaratovStandardTime**          | (UTC+04:00) Saratov                                           | Yes                    |
| **GeorgianStandardTime**         | (UTC+04:00) Tbilisi                                           | No                     |
| **VolgogradStandardTime**        | (UTC+04:00) Volgograd                                         | Yes                    |
| **CaucasusStandardTime**         | (UTC+04:00) Yerevan                                           | Yes                    |
| **AfghanistanStandardTime**      | (UTC+04:30) Kabul                                             | No                     |
| **WestAsiaStandardTime**         | (UTC+05:00) Ashgabat, Tashkent                                | No                     |
| **EkaterinburgStandardTime**     | (UTC+05:00) Ekaterinburg                                      | Yes                    |
| **PakistanStandardTime**         | (UTC+05:00) Islamabad, Karachi                                | Yes                    |
| **IndiaStandardTime**            | (UTC+05:30) Chennai, Kolkata, Mumbai, New Delhi               | No                     |
| **SriLankaStandardTime**         | (UTC+05:30) Sri Jayawardenepura                               | No                     |
| **NepalStandardTime**            | (UTC+05:45) Kathmandu                                         | No                     |
| **CentralAsiaStandardTime**      | (UTC+06:00) Astana                                            | No                     |
| **BangladeshStandardTime**       | (UTC+06:00) Dhaka                                             | Yes                    |
| **OmskStandardTime**             | (UTC+06:00) Omsk                                              | Yes                    |
| **MyanmarStandardTime**          | (UTC+06:30) Yangon (Rangoon)                                  | No                     |
| **SEAsiaStandardTime**           | (UTC+07:00) Bangkok, Hanoi, Jakarta                           | No                     |
| **AltaiStandardTime**            | (UTC+07:00) Barnaul, Gorno-Altaysk                            | Yes                    |
| **W.MongoliaStandardTime**       | (UTC+07:00) Hovd                                              | Yes                    |
| **NorthAsiaStandardTime**        | (UTC+07:00) Krasnoyarsk                                       | Yes                    |
| **N.CentralAsiaStandardTime**    | (UTC+07:00) Novosibirsk                                       | Yes                    |
| **TomskStandardTime**            | (UTC+07:00) Tomsk                                             | Yes                    |
| **ChinaStandardTime**            | (UTC+08:00) Beijing, Chongqing, Hong Kong, Urumqi             | No                     |
| **NorthAsiaEastStandardTime**    | (UTC+08:00) Irkutsk                                           | Yes                    |
| **SingaporeStandardTime**        | (UTC+08:00) Kuala Lumpur, Singapore                           | No                     |
| **W.AustraliaStandardTime**      | (UTC+08:00) Perth                                             | Yes                    |
| **TaipeiStandardTime**           | (UTC+08:00) Taipei                                            | No                     |
| **UlaanbaatarStandardTime**      | (UTC+08:00) Ulaanbaatar                                       | Yes                    |
| **AusCentralW.StandardTime**     | (UTC+08:45) Eucla                                             | No                     |
| **TransbaikalStandardTime**      | (UTC+09:00) Chita                                             | Yes                    |
| **TokyoStandardTime**            | (UTC+09:00) Osaka, Sapporo, Tokyo                             | No                     |
| **NorthKoreaStandardTime**       | (UTC+09:00) Pyongyang                                         | Yes                    |
| **KoreaStandardTime**            | (UTC+09:00) Seoul                                             | No                     |
| **YakutskStandardTime**          | (UTC+09:00) Yakutsk                                           | Yes                    |
| **Cen.AustraliaStandardTime**    | (UTC+09:30) Adelaide                                          | Yes                    |
| **AUSCentralStandardTime**       | (UTC+09:30) Darwin                                            | No                     |
| **E.AustraliaStandardTime**      | (UTC+10:00) Brisbane                                          | No                     |
| **AUSEasternStandardTime**       | (UTC+10:00) Canberra, Melbourne, Sydney                       | Yes                    |
| **WestPacificStandardTime**      | (UTC+10:00) Guam, Port Moresby                                | No                     |
| **TasmaniaStandardTime**         | (UTC+10:00) Hobart                                            | Yes                    |
| **VladivostokStandardTime**      | (UTC+10:00) Vladivostok                                       | Yes                    |
| **LordHoweStandardTime**         | (UTC+10:30) Lord Howe Island                                  | Yes                    |
| **BougainvilleStandardTime**     | (UTC+11:00) Bougainville Island                               | Yes                    |
| **RussiaTimeZone10**             | (UTC+11:00) Chokurdakh                                        | Yes                    |
| **MagadanStandardTime**          | (UTC+11:00) Magadan                                           | Yes                    |
| **NorfolkStandardTime**          | (UTC+11:00) Norfolk Island                                    | Yes                    |
| **SakhalinStandardTime**         | (UTC+11:00) Sakhalin                                          | Yes                    |
| **CentralPacificStandardTime**   | (UTC+11:00) Solomon Is., New Caledonia                        | No                     |
| **RussiaTimeZone11**             | (UTC+12:00) Anadyr, Petropavlovsk-Kamchatsky                  | Yes                    |
| **NewZealandStandardTime**       | (UTC+12:00) Auckland, Wellington                              | Yes                    |
| **UTC+12**                       | (UTC+12:00) Coordinated Universal Time+12                     | No                     |
| **FijiStandardTime**             | (UTC+12:00) Fiji                                              | Yes                    |
| **KamchatkaStandardTime**        | (UTC+12:00) Petropavlovsk-Kamchatsky - Old                    | Yes                    |
| **ChathamIslandsStandardTime**   | (UTC+12:45) Chatham Islands                                   | Yes                    |
| **UTC+13**                       | (UTC+13:00) Coordinated Universal Time+13                     | No                     |
| **TongaStandardTime**            | (UTC+13:00) Nuku'alofa                                        | Yes                    |
| **SamoaStandardTime**            | (UTC+13:00) Samoa                                             | Yes                    |
| **LineIslandsStandardTime**      | (UTC+14:00) Kiritimati Island                                 | No                     |
