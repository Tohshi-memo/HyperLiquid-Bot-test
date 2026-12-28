# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T17:22:32.664310+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.08` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0329` n `13`; crypto_alt avg `0.1002` n `240`; crypto_major avg `0.1735` n `8`; equity avg `0.0407` n `206`; fx avg `0.0015` n `6`; index avg `0.0009` n `27`; metal avg `-0.0064` n `21`; unknown avg `-0.2583` n `1376`
- 1h: commodity avg `-0.0514` n `13`; crypto_alt avg `0.1632` n `240`; crypto_major avg `0.5934` n `8`; equity avg `0.3404` n `206`; fx avg `-0.0091` n `6`; index avg `0.0284` n `27`; metal avg `-0.0196` n `21`; unknown avg `4.9789` n `1348`
- 4h: commodity avg `-0.5405` n `13`; crypto_alt avg `-0.5296` n `240`; crypto_major avg `0.0466` n `8`; equity avg `0.5153` n `206`; fx avg `-0.0662` n `6`; index avg `0.0592` n `27`; metal avg `0.0153` n `21`; unknown avg `16.4099` n `1298`
- 24h: commodity avg `-0.9205` n `13`; crypto_alt avg `-3.5211` n `240`; crypto_major avg `-2.3345` n `8`; equity avg `-1.553` n `206`; fx avg `0.0581` n `6`; index avg `-0.0793` n `27`; metal avg `-0.5002` n `21`; unknown avg `23.2593` n `989`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1872`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1364`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1244`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1181`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1127`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1088`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1056`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0956`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0948`, n `668`, weak_sample_signal
