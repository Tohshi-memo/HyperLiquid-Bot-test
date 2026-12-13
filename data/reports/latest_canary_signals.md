# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T15:22:24.785541+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `70.5` - News risk is high; compare crypto drawdown vs metal/index behavior.

## Class Returns

- 15m: commodity avg `-0.0003` n `13`; crypto_alt avg `-0.0881` n `240`; crypto_major avg `-0.1009` n `8`; equity avg `-0.0417` n `169`; fx avg `0.0039` n `6`; index avg `-0.0038` n `27`; metal avg `-0.0004` n `21`; unknown avg `-0.2267` n `1275`
- 1h: commodity avg `0.0298` n `13`; crypto_alt avg `-0.0845` n `240`; crypto_major avg `0.1415` n `8`; equity avg `0.0131` n `169`; fx avg `0.0052` n `6`; index avg `-0.0004` n `27`; metal avg `0.0095` n `21`; unknown avg `0.1642` n `1259`
- 4h: commodity avg `0.0367` n `13`; crypto_alt avg `-0.2488` n `240`; crypto_major avg `0.1787` n `8`; equity avg `0.0665` n `169`; fx avg `0.0114` n `6`; index avg `0.0073` n `27`; metal avg `0.0096` n `21`; unknown avg `292.7789` n `1222`
- 24h: commodity avg `0.045` n `13`; crypto_alt avg `0.4079` n `240`; crypto_major avg `0.1054` n `8`; equity avg `0.1661` n `169`; fx avg `0.0155` n `6`; index avg `0.018` n `27`; metal avg `0.0269` n `21`; unknown avg `312.6066` n `1100`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1481`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1455`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1308`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1125`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1073`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1056`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1034`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0905`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.089`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0869`, n `668`, weak_sample_signal
