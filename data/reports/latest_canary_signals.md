# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T17:37:38.350968+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.07` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0162` n `13`; crypto_alt avg `-0.1693` n `240`; crypto_major avg `-0.2785` n `8`; equity avg `-0.0511` n `206`; fx avg `0.0043` n `6`; index avg `-0.0084` n `27`; metal avg `-0.0259` n `21`; unknown avg `0.7825` n `1378`
- 1h: commodity avg `0.0121` n `13`; crypto_alt avg `0.1107` n `240`; crypto_major avg `0.2657` n `8`; equity avg `0.1386` n `206`; fx avg `-0.0002` n `6`; index avg `0.011` n `27`; metal avg `0.0108` n `21`; unknown avg `8.2947` n `1344`
- 4h: commodity avg `-0.6038` n `13`; crypto_alt avg `-0.7485` n `240`; crypto_major avg `-0.5895` n `8`; equity avg `0.332` n `206`; fx avg `-0.0485` n `6`; index avg `0.0371` n `27`; metal avg `-0.0376` n `21`; unknown avg `183.3888` n `1296`
- 24h: commodity avg `-0.9315` n `13`; crypto_alt avg `-3.7107` n `240`; crypto_major avg `-2.6267` n `8`; equity avg `-1.6072` n `206`; fx avg `0.0624` n `6`; index avg `-0.0903` n `27`; metal avg `-0.5253` n `21`; unknown avg `251.4355` n `987`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1833`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1353`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1243`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1179`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.113`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1065`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1056`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1018`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0956`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0947`, n `668`, weak_sample_signal
