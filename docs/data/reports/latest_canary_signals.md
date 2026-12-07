# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T11:52:28.211399+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0889` n `13`; crypto_alt avg `-0.1561` n `240`; crypto_major avg `-0.305` n `8`; equity avg `0.1539` n `169`; fx avg `0.0021` n `6`; index avg `0.0111` n `27`; metal avg `-0.0861` n `21`; unknown avg `0.3889` n `1270`
- 1h: commodity avg `-0.1749` n `13`; crypto_alt avg `-0.2217` n `240`; crypto_major avg `-0.4992` n `8`; equity avg `0.1702` n `169`; fx avg `0.0184` n `6`; index avg `0.0226` n `27`; metal avg `-0.1122` n `21`; unknown avg `0.1859` n `1256`
- 4h: commodity avg `-0.312` n `13`; crypto_alt avg `-0.2786` n `240`; crypto_major avg `-0.4157` n `8`; equity avg `-0.1042` n `169`; fx avg `0.047` n `6`; index avg `0.0138` n `27`; metal avg `-0.1876` n `21`; unknown avg `150.4302` n `1076`
- 24h: commodity avg `-0.196` n `13`; crypto_alt avg `2.6103` n `240`; crypto_major avg `3.4613` n `8`; equity avg `-0.5202` n `169`; fx avg `-0.0281` n `6`; index avg `0.0428` n `27`; metal avg `-0.1676` n `21`; unknown avg `157.8299` n `1025`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1479`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1263`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1254`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1055`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0968`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.09`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0893`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0863`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0855`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.082`, n `668`, weak_sample_signal
