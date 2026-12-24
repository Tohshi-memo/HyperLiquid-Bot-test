# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T09:37:42.859600+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0096` n `13`; crypto_alt avg `0.2677` n `240`; crypto_major avg `0.2101` n `8`; equity avg `-0.0044` n `198`; fx avg `0.0003` n `6`; index avg `0.0018` n `27`; metal avg `-0.0771` n `21`; unknown avg `-0.1667` n `1364`
- 1h: commodity avg `-0.037` n `13`; crypto_alt avg `0.0555` n `240`; crypto_major avg `-0.0689` n `8`; equity avg `0.0104` n `198`; fx avg `-0.023` n `6`; index avg `-0.004` n `27`; metal avg `-0.055` n `21`; unknown avg `257.9679` n `1350`
- 4h: commodity avg `-0.2629` n `13`; crypto_alt avg `1.3279` n `240`; crypto_major avg `1.2604` n `8`; equity avg `0.1887` n `198`; fx avg `-0.007` n `6`; index avg `-0.045` n `27`; metal avg `0.0441` n `21`; unknown avg `14.6759` n `1276`
- 24h: commodity avg `-0.4636` n `13`; crypto_alt avg `2.0029` n `240`; crypto_major avg `2.5304` n `8`; equity avg `1.9325` n `197`; fx avg `-0.0752` n `6`; index avg `0.1015` n `27`; metal avg `0.6215` n `21`; unknown avg `25.4979` n `1075`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1379`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1225`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.104`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1038`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0949`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0944`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0921`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0829`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0821`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0767`, n `668`, weak_sample_signal
