# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T01:37:29.306763+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0105` n `13`; crypto_alt avg `0.1838` n `240`; crypto_major avg `0.1044` n `8`; equity avg `-0.0269` n `169`; fx avg `0.0027` n `6`; index avg `-0.0066` n `27`; metal avg `-0.0143` n `21`; unknown avg `2.1249` n `1271`
- 1h: commodity avg `0.0012` n `13`; crypto_alt avg `0.3988` n `240`; crypto_major avg `0.765` n `8`; equity avg `0.3227` n `169`; fx avg `0.0066` n `6`; index avg `0.0204` n `27`; metal avg `-0.0157` n `21`; unknown avg `2.1634` n `1259`
- 4h: commodity avg `0.0099` n `13`; crypto_alt avg `0.4392` n `240`; crypto_major avg `0.2699` n `8`; equity avg `0.1215` n `169`; fx avg `-0.0136` n `6`; index avg `-0.0922` n `27`; metal avg `-0.0285` n `21`; unknown avg `337.8296` n `1223`
- 24h: commodity avg `0.0831` n `13`; crypto_alt avg `2.7726` n `240`; crypto_major avg `0.5243` n `8`; equity avg `1.02` n `169`; fx avg `0.0465` n `6`; index avg `0.0009` n `27`; metal avg `0.0095` n `21`; unknown avg `249.5273` n `1050`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1175`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.112`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0935`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0923`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0859`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0832`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0795`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0781`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0749`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0665`, n `668`, weak_sample_signal
