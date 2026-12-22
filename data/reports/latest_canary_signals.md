# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T03:22:42.983385+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0092` n `13`; crypto_alt avg `0.0969` n `240`; crypto_major avg `0.0662` n `8`; equity avg `-0.0313` n `188`; fx avg `-0.0008` n `6`; index avg `0.007` n `27`; metal avg `0.0677` n `21`; unknown avg `0.0348` n `1296`
- 1h: commodity avg `0.0278` n `13`; crypto_alt avg `0.5148` n `240`; crypto_major avg `0.6695` n `8`; equity avg `-0.0175` n `188`; fx avg `-0.0093` n `6`; index avg `0.0096` n `27`; metal avg `-0.0084` n `21`; unknown avg `0.5604` n `1274`
- 4h: commodity avg `-0.0411` n `13`; crypto_alt avg `0.2416` n `240`; crypto_major avg `0.5925` n `8`; equity avg `-0.5639` n `188`; fx avg `0.0181` n `6`; index avg `-0.0804` n `27`; metal avg `-0.0376` n `21`; unknown avg `1.5713` n `1264`
- 24h: commodity avg `0.2716` n `13`; crypto_alt avg `-1.9695` n `240`; crypto_major avg `-1.0549` n `8`; equity avg `-0.834` n `187`; fx avg `-0.0074` n `6`; index avg `-0.0738` n `27`; metal avg `-0.2206` n `21`; unknown avg `0.3816` n `818`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1112`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0957`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0923`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0793`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0779`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0764`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.076`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0748`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.061`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0562`, n `668`, weak_sample_signal
