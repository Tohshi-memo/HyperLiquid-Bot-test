# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T22:52:26.616195+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-3.4594` - Commodity perps and crypto are moving differently; check macro-linked stress.
- polymarket_volume_spike: score `3.34` - Polymarket crypto volume is unusually high.
- 4h_index_leads_crypto: score `2.7456` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-2.7303` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `-2.1594` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0394` n `13`; crypto_alt avg `-0.4874` n `240`; crypto_major avg `-0.2918` n `8`; equity avg `-0.2279` n `212`; fx avg `-0.005` n `6`; index avg `-0.0336` n `27`; metal avg `-0.0226` n `21`; unknown avg `0.9514` n `1505`
- 1h: commodity avg `0.3335` n `13`; crypto_alt avg `-0.6704` n `240`; crypto_major avg `-0.3559` n `8`; equity avg `-0.2066` n `212`; fx avg `-0.0156` n `6`; index avg `-0.0307` n `27`; metal avg `-0.0177` n `21`; unknown avg `-0.1395` n `1457`
- 4h: commodity avg `0.6267` n `13`; crypto_alt avg `-2.6955` n `240`; crypto_major avg `-2.8327` n `8`; equity avg `-0.6733` n `212`; fx avg `-0.0253` n `6`; index avg `-0.0871` n `27`; metal avg `-0.1024` n `21`; unknown avg `1.0131` n `1239`
- 24h: commodity avg `0.7299` n `13`; crypto_alt avg `-1.5277` n `240`; crypto_major avg `-2.2702` n `8`; equity avg `-0.5131` n `212`; fx avg `0.0009` n `6`; index avg `-0.0721` n `27`; metal avg `-0.1204` n `21`; unknown avg `0.7269` n `1080`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1326`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.127`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.118`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1109`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1103`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1075`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.1055`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1023`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1006`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0999`, n `668`, weak_sample_signal
