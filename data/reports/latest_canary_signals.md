# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T10:07:29.394480+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.0001` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0594` n `13`; crypto_alt avg `0.0316` n `240`; crypto_major avg `0.1727` n `8`; equity avg `0.0826` n `169`; fx avg `0.002` n `6`; index avg `0.0042` n `27`; metal avg `-0.007` n `21`; unknown avg `0.461` n `1263`
- 1h: commodity avg `0.0249` n `13`; crypto_alt avg `0.1039` n `240`; crypto_major avg `0.0045` n `8`; equity avg `0.1218` n `169`; fx avg `0.0196` n `6`; index avg `0.0121` n `27`; metal avg `-0.024` n `21`; unknown avg `1.4529` n `1263`
- 4h: commodity avg `-0.0765` n `13`; crypto_alt avg `-0.6913` n `240`; crypto_major avg `-0.9836` n `8`; equity avg `0.1927` n `169`; fx avg `0.0232` n `6`; index avg `0.0165` n `27`; metal avg `-0.2938` n `21`; unknown avg `420.1377` n `1061`
- 24h: commodity avg `0.2408` n `13`; crypto_alt avg `-0.3755` n `240`; crypto_major avg `-1.0179` n `8`; equity avg `-0.6375` n `169`; fx avg `0.018` n `6`; index avg `-0.0406` n `27`; metal avg `-0.5807` n `21`; unknown avg `0.3434` n `982`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1663`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1165`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1147`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1101`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1094`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1018`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1016`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0968`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0856`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0787`, n `668`, weak_sample_signal
