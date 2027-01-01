# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T12:52:29.469342+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `70.37` - News risk is high; compare crypto drawdown vs metal/index behavior.

## Class Returns

- 15m: commodity avg `0.0055` n `13`; crypto_alt avg `-0.0431` n `240`; crypto_major avg `-0.1326` n `8`; equity avg `-0.0346` n `212`; fx avg `0.0022` n `6`; index avg `-0.0038` n `27`; metal avg `-0.005` n `21`; unknown avg `0.3496` n `1507`
- 1h: commodity avg `-0.0218` n `13`; crypto_alt avg `0.0504` n `240`; crypto_major avg `-0.1696` n `8`; equity avg `-0.0146` n `212`; fx avg `-0.0002` n `6`; index avg `0.0032` n `27`; metal avg `-0.018` n `21`; unknown avg `0.8709` n `1463`
- 4h: commodity avg `-0.0588` n `13`; crypto_alt avg `0.899` n `240`; crypto_major avg `0.4304` n `8`; equity avg `-0.0273` n `212`; fx avg `-0.0024` n `6`; index avg `0.0052` n `27`; metal avg `-0.004` n `21`; unknown avg `1.4528` n `1451`
- 24h: commodity avg `-0.0003` n `13`; crypto_alt avg `-1.012` n `240`; crypto_major avg `-2.0453` n `8`; equity avg `-0.3513` n `212`; fx avg `-0.0432` n `6`; index avg `-0.0348` n `27`; metal avg `0.1781` n `21`; unknown avg `-0.002` n `1058`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1491`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.135`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1313`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1283`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.119`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.118`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1147`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0945`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0935`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0914`, n `668`, weak_sample_signal
