# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T15:22:40.055718+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-2.0337` - Commodity perps and crypto are moving differently; check macro-linked stress.

## Class Returns

- 15m: commodity avg `-0.0156` n `13`; crypto_alt avg `-0.4027` n `240`; crypto_major avg `-0.3761` n `8`; equity avg `-0.3021` n `168`; fx avg `0.005` n `6`; index avg `-0.0599` n `27`; metal avg `-0.1488` n `21`; unknown avg `0.5217` n `1262`
- 1h: commodity avg `0.2495` n `13`; crypto_alt avg `-0.0388` n `240`; crypto_major avg `-0.374` n `8`; equity avg `0.314` n `168`; fx avg `-0.0594` n `6`; index avg `-0.0187` n `27`; metal avg `-0.2431` n `21`; unknown avg `0.5197` n `1258`
- 4h: commodity avg `1.0309` n `13`; crypto_alt avg `-0.6106` n `240`; crypto_major avg `-1.0028` n `8`; equity avg `-0.2503` n `168`; fx avg `-0.1053` n `6`; index avg `-0.0794` n `27`; metal avg `-0.4648` n `21`; unknown avg `3.2653` n `1252`
- 24h: commodity avg `0.8792` n `13`; crypto_alt avg `2.996` n `240`; crypto_major avg `2.7769` n `8`; equity avg `2.2001` n `168`; fx avg `-0.0071` n `6`; index avg `0.1269` n `27`; metal avg `-0.0734` n `21`; unknown avg `45.4628` n `1120`

## Correlations

- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0796`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0751`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0747`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0649`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0641`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.061`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0554`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0553`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.048`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `0.0479`, n `668`, weak_sample_signal
