# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T21:07:40.891101+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-1.8582` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.7527` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0365` n `13`; crypto_alt avg `0.0892` n `240`; crypto_major avg `0.1157` n `8`; equity avg `-0.2863` n `169`; fx avg `0.0046` n `6`; index avg `-0.0313` n `27`; metal avg `-0.0172` n `21`; unknown avg `1.7405` n `1210`
- 1h: commodity avg `-0.0121` n `13`; crypto_alt avg `0.4568` n `240`; crypto_major avg `0.3347` n `8`; equity avg `-0.2148` n `169`; fx avg `-0.0047` n `6`; index avg `0.0049` n `27`; metal avg `-0.0201` n `21`; unknown avg `15.9047` n `1203`
- 4h: commodity avg `0.0007` n `13`; crypto_alt avg `-1.445` n `240`; crypto_major avg `-1.8404` n `8`; equity avg `-1.0369` n `169`; fx avg `-0.0267` n `6`; index avg `-0.0877` n `27`; metal avg `0.0178` n `21`; unknown avg `15.6148` n `1175`
- 24h: commodity avg `-0.8342` n `13`; crypto_alt avg `-4.3297` n `240`; crypto_major avg `-5.0931` n `8`; equity avg `-3.8845` n `169`; fx avg `0.0211` n `6`; index avg `-0.4745` n `27`; metal avg `0.1792` n `21`; unknown avg `12.1744` n `1053`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1184`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1051`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1031`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0918`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0865`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0854`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0848`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0821`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0801`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0732`, n `668`, weak_sample_signal
