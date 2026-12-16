# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T04:37:34.588884+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0163` n `13`; crypto_alt avg `-0.0824` n `240`; crypto_major avg `-0.1928` n `8`; equity avg `0.0181` n `169`; fx avg `-0.0059` n `6`; index avg `-0.007` n `27`; metal avg `-0.0274` n `21`; unknown avg `0.2227` n `1278`
- 1h: commodity avg `-0.0441` n `13`; crypto_alt avg `-0.2643` n `240`; crypto_major avg `0.0339` n `8`; equity avg `0.0485` n `169`; fx avg `-0.0376` n `6`; index avg `-0.0363` n `27`; metal avg `0.0273` n `21`; unknown avg `-0.2318` n `1252`
- 4h: commodity avg `0.2009` n `13`; crypto_alt avg `1.1472` n `240`; crypto_major avg `0.9205` n `8`; equity avg `2.0636` n `169`; fx avg `-0.0887` n `6`; index avg `0.2537` n `27`; metal avg `0.0296` n `21`; unknown avg `4.0967` n `1246`
- 24h: commodity avg `-0.1389` n `13`; crypto_alt avg `1.5427` n `240`; crypto_major avg `1.2336` n `8`; equity avg `0.8167` n `169`; fx avg `0.1239` n `6`; index avg `0.0331` n `27`; metal avg `0.049` n `21`; unknown avg `44.9561` n `1125`

## Correlations

- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1612`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1561`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1524`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1474`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1202`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1201`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1199`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1189`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1114`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0992`, n `668`, weak_sample_signal
