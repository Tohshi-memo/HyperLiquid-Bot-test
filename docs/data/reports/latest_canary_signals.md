# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T00:37:27.580075+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.007` n `13`; crypto_alt avg `0.0313` n `240`; crypto_major avg `0.2329` n `8`; equity avg `0.0253` n `169`; fx avg `0.0014` n `6`; index avg `0.0303` n `27`; metal avg `0.0008` n `21`; unknown avg `18.9093` n `1271`
- 1h: commodity avg `0.0187` n `13`; crypto_alt avg `1.0256` n `240`; crypto_major avg `1.241` n `8`; equity avg `0.2006` n `169`; fx avg `-0.0162` n `6`; index avg `-0.0496` n `27`; metal avg `0.0385` n `21`; unknown avg `3.7573` n `1245`
- 4h: commodity avg `0.0391` n `13`; crypto_alt avg `1.1634` n `240`; crypto_major avg `0.7043` n `8`; equity avg `-0.0878` n `169`; fx avg `0.0304` n `6`; index avg `-0.109` n `27`; metal avg `0.0116` n `21`; unknown avg `3.0968` n `1203`
- 24h: commodity avg `0.0033` n `13`; crypto_alt avg `1.3666` n `240`; crypto_major avg `-1.469` n `8`; equity avg `0.4928` n `169`; fx avg `0.0462` n `6`; index avg `-0.0328` n `27`; metal avg `0.0288` n `21`; unknown avg `253.1495` n `1050`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1207`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1149`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0956`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0939`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0848`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.083`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.083`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0786`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0768`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0708`, n `668`, weak_sample_signal
