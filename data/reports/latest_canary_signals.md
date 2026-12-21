# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T11:22:44.206996+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.3255` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0157` n `13`; crypto_alt avg `0.0333` n `240`; crypto_major avg `0.1674` n `8`; equity avg `-0.0328` n `172`; fx avg `-0.0022` n `6`; index avg `-0.011` n `27`; metal avg `0.0005` n `21`; unknown avg `0.3125` n `1287`
- 1h: commodity avg `0.23` n `13`; crypto_alt avg `-0.1231` n `240`; crypto_major avg `0.0201` n `8`; equity avg `-0.2895` n `172`; fx avg `-0.0026` n `6`; index avg `-0.016` n `27`; metal avg `0.0256` n `21`; unknown avg `1.4385` n `1263`
- 4h: commodity avg `0.187` n `13`; crypto_alt avg `-1.205` n `240`; crypto_major avg `-1.3214` n `8`; equity avg `-0.1492` n `172`; fx avg `0.0288` n `6`; index avg `0.0041` n `27`; metal avg `-0.0229` n `21`; unknown avg `186.1855` n `1039`
- 24h: commodity avg `0.0436` n `13`; crypto_alt avg `-2.8989` n `240`; crypto_major avg `-2.4173` n `8`; equity avg `1.1725` n `172`; fx avg `-0.1074` n `6`; index avg `0.1102` n `27`; metal avg `-0.0047` n `21`; unknown avg `1.5136` n `875`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1187`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0871`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0693`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0683`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0682`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0651`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0557`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.055`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0543`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0541`, n `668`, weak_sample_signal
