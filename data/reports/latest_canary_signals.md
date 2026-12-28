# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T23:22:30.509793+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.27` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.1449` n `13`; crypto_alt avg `0.2861` n `240`; crypto_major avg `0.3016` n `8`; equity avg `0.1881` n `206`; fx avg `-0.0071` n `6`; index avg `0.0272` n `27`; metal avg `0.0322` n `21`; unknown avg `0.3531` n `1400`
- 1h: commodity avg `-0.2026` n `13`; crypto_alt avg `0.5618` n `240`; crypto_major avg `0.5855` n `8`; equity avg `0.1509` n `206`; fx avg `-0.0212` n `6`; index avg `0.019` n `27`; metal avg `0.043` n `21`; unknown avg `-0.0239` n `1376`
- 4h: commodity avg `-0.1373` n `13`; crypto_alt avg `0.7862` n `240`; crypto_major avg `0.7226` n `8`; equity avg `0.4571` n `206`; fx avg `-0.0045` n `6`; index avg `0.0339` n `27`; metal avg `0.0255` n `21`; unknown avg `169.5328` n `1182`
- 24h: commodity avg `-0.6884` n `13`; crypto_alt avg `-1.1868` n `240`; crypto_major avg `-0.6259` n `8`; equity avg `-0.6204` n `206`; fx avg `0.0671` n `6`; index avg `0.015` n `27`; metal avg `-0.2985` n `21`; unknown avg `8.977` n `937`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.131`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1149`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.107`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1006`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1006`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0953`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0924`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0908`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0897`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0875`, n `668`, weak_sample_signal
