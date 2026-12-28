# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T01:07:33.290079+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- risk_on_context: score `70.0` - Risk-on score is high; shorts need stricter confirmation.
- polymarket_volume_spike: score `2.66` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0364` n `13`; crypto_alt avg `0.3643` n `240`; crypto_major avg `0.4446` n `8`; equity avg `0.175` n `206`; fx avg `0.0059` n `6`; index avg `0.017` n `27`; metal avg `0.1297` n `21`; unknown avg `1.1111` n `1347`
- 1h: commodity avg `-0.0916` n `13`; crypto_alt avg `0.1727` n `240`; crypto_major avg `0.4624` n `8`; equity avg `0.0842` n `206`; fx avg `0.017` n `6`; index avg `0.0113` n `27`; metal avg `0.2097` n `21`; unknown avg `1.3523` n `1345`
- 4h: commodity avg `-0.5429` n `13`; crypto_alt avg `-0.7768` n `240`; crypto_major avg `-0.4978` n `8`; equity avg `-0.1633` n `206`; fx avg `0.0431` n `6`; index avg `-0.0427` n `27`; metal avg `-0.0846` n `21`; unknown avg `0.7884` n `1289`
- 24h: commodity avg `-0.5632` n `13`; crypto_alt avg `-0.8167` n `240`; crypto_major avg `-0.0921` n `8`; equity avg `-0.073` n `206`; fx avg `0.0479` n `6`; index avg `-0.0255` n `27`; metal avg `0.0111` n `21`; unknown avg `172.4825` n `1005`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1434`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1393`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1322`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1294`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1105`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0979`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0888`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0883`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0869`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0783`, n `668`, weak_sample_signal
