# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T01:22:45.587607+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.0087` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.004` n `13`; crypto_alt avg `-0.105` n `240`; crypto_major avg `-0.1627` n `8`; equity avg `-0.2181` n `168`; fx avg `-0.0216` n `6`; index avg `-0.0197` n `27`; metal avg `0.0393` n `21`; unknown avg `158.1843` n `1264`
- 1h: commodity avg `0.111` n `13`; crypto_alt avg `-0.1609` n `240`; crypto_major avg `-0.2611` n `8`; equity avg `0.1326` n `168`; fx avg `-0.0185` n `6`; index avg `0.0316` n `27`; metal avg `-0.1228` n `21`; unknown avg `8.5612` n `1260`
- 4h: commodity avg `0.0851` n `13`; crypto_alt avg `-1.209` n `240`; crypto_major avg `-0.9476` n `8`; equity avg `-0.1915` n `168`; fx avg `-0.0182` n `6`; index avg `0.0611` n `27`; metal avg `-0.2119` n `21`; unknown avg `9.2199` n `1224`
- 24h: commodity avg `1.3466` n `13`; crypto_alt avg `0.2522` n `240`; crypto_major avg `0.2926` n `8`; equity avg `1.9301` n `168`; fx avg `0.0624` n `6`; index avg `0.2478` n `27`; metal avg `-0.0282` n `21`; unknown avg `5.4024` n `1100`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0738`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0736`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0711`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0606`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0597`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0558`, n `668`, weak_sample_signal
- news_risk_score -> index_forward_1h_return_pct: corr `0.0543`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0524`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0514`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0509`, n `668`, weak_sample_signal
