# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T21:22:53.440654+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0158` n `13`; crypto_alt avg `0.0508` n `240`; crypto_major avg `0.016` n `8`; equity avg `0.1121` n `170`; fx avg `-0.0108` n `6`; index avg `-0.0065` n `27`; metal avg `-0.0143` n `21`; unknown avg `0.2329` n `1279`
- 1h: commodity avg `0.0421` n `13`; crypto_alt avg `-0.0921` n `240`; crypto_major avg `-0.1027` n `8`; equity avg `0.5389` n `170`; fx avg `-0.0226` n `6`; index avg `0.0033` n `27`; metal avg `-0.0259` n `21`; unknown avg `4.7474` n `1087`
- 4h: commodity avg `0.028` n `13`; crypto_alt avg `0.336` n `240`; crypto_major avg `0.6217` n `8`; equity avg `0.618` n `170`; fx avg `-0.022` n `6`; index avg `-0.0119` n `27`; metal avg `0.0649` n `21`; unknown avg `2.5495` n `1075`
- 24h: commodity avg `-0.0071` n `13`; crypto_alt avg `0.0564` n `240`; crypto_major avg `-0.1581` n `8`; equity avg `1.8496` n `170`; fx avg `-0.0669` n `6`; index avg `0.1175` n `27`; metal avg `-0.28` n `21`; unknown avg `-0.3061` n `957`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1212`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1122`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0855`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0824`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0807`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0806`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0787`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0757`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0754`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0739`, n `668`, weak_sample_signal
