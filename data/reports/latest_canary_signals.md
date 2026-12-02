# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T23:07:26.826703+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0146` n `13`; crypto_alt avg `-0.2306` n `240`; crypto_major avg `-0.1471` n `8`; equity avg `-0.2216` n `168`; fx avg `-0.0016` n `6`; index avg `-0.0282` n `27`; metal avg `-0.0326` n `21`; unknown avg `0.007` n `1245`
- 1h: commodity avg `-0.006` n `13`; crypto_alt avg `-0.2688` n `240`; crypto_major avg `-0.3363` n `8`; equity avg `-0.2579` n `168`; fx avg `0.0158` n `6`; index avg `-0.033` n `27`; metal avg `-0.0298` n `21`; unknown avg `163.6284` n `1219`
- 4h: commodity avg `-0.1017` n `13`; crypto_alt avg `-0.4109` n `240`; crypto_major avg `-0.8295` n `8`; equity avg `-0.8385` n `168`; fx avg `0.0108` n `6`; index avg `-0.0815` n `27`; metal avg `-0.0364` n `21`; unknown avg `8.1991` n `1139`
- 24h: commodity avg `0.2008` n `13`; crypto_alt avg `-0.3604` n `240`; crypto_major avg `-1.1996` n `8`; equity avg `0.1413` n `168`; fx avg `-0.0652` n `6`; index avg `-0.04` n `27`; metal avg `0.7728` n `21`; unknown avg `415.8123` n `1028`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0782`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0771`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0746`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0633`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0598`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0563`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0558`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.055`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0495`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0455`, n `668`, weak_sample_signal
