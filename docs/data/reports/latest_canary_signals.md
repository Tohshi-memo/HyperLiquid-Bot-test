# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T13:07:41.600031+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0306` n `13`; crypto_alt avg `-0.1321` n `240`; crypto_major avg `-0.1593` n `8`; equity avg `-0.1726` n `170`; fx avg `-0.006` n `6`; index avg `-0.0151` n `27`; metal avg `-0.0368` n `21`; unknown avg `-0.0583` n `1263`
- 1h: commodity avg `-0.0095` n `13`; crypto_alt avg `-0.0597` n `240`; crypto_major avg `-0.1309` n `8`; equity avg `-0.243` n `170`; fx avg `-0.0306` n `6`; index avg `-0.0235` n `27`; metal avg `-0.0078` n `21`; unknown avg `-0.0135` n `1261`
- 4h: commodity avg `0.0968` n `13`; crypto_alt avg `-0.1996` n `240`; crypto_major avg `0.0359` n `8`; equity avg `0.4141` n `170`; fx avg `-0.0195` n `6`; index avg `0.044` n `27`; metal avg `-0.0294` n `21`; unknown avg `-0.3019` n `1251`
- 24h: commodity avg `-0.3455` n `13`; crypto_alt avg `0.1418` n `240`; crypto_major avg `-1.4891` n `8`; equity avg `0.8628` n `170`; fx avg `0.0414` n `6`; index avg `0.1683` n `27`; metal avg `-0.4575` n `21`; unknown avg `280.5217` n `1110`

## Correlations

- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1319`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1293`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.127`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0973`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0935`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0856`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0813`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0797`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0786`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0753`, n `668`, weak_sample_signal
