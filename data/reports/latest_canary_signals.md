# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T21:37:23.463381+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_index_leads_crypto: score `1.3636` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_index_leads_crypto: score `1.3356` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0246` n `13`; crypto_alt avg `-0.6102` n `239`; crypto_major avg `-0.6918` n `8`; equity avg `-0.2406` n `168`; fx avg `0.0056` n `6`; index avg `-0.0185` n `27`; metal avg `-0.0752` n `21`; unknown avg `2.0505` n `1259`
- 1h: commodity avg `-0.0289` n `13`; crypto_alt avg `-1.2607` n `239`; crypto_major avg `-1.4221` n `8`; equity avg `-0.7391` n `168`; fx avg `0.0154` n `6`; index avg `-0.0585` n `27`; metal avg `-0.1156` n `21`; unknown avg `1.001` n `1219`
- 4h: commodity avg `0.0269` n `13`; crypto_alt avg `-1.2594` n `239`; crypto_major avg `-1.3988` n `8`; equity avg `-0.601` n `168`; fx avg `-0.0058` n `6`; index avg `-0.0632` n `27`; metal avg `-0.0783` n `20`; unknown avg `85.7912` n `1195`
- 24h: commodity avg `-0.0433` n `13`; crypto_alt avg `-0.1888` n `239`; crypto_major avg `0.3935` n `8`; equity avg `1.2149` n `168`; fx avg `0.0287` n `6`; index avg `0.1487` n `27`; metal avg `-0.0338` n `20`; unknown avg `119.5906` n `1028`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1566`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1469`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1268`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1259`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0917`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0876`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0729`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0667`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0643`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0632`, n `668`, weak_sample_signal
