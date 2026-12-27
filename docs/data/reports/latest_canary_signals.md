# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T04:22:27.813465+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0011` n `13`; crypto_alt avg `-0.08` n `240`; crypto_major avg `-0.0653` n `8`; equity avg `-0.0031` n `206`; fx avg `0.0` n `6`; index avg `-0.0009` n `27`; metal avg `-0.0015` n `21`; unknown avg `6.2727` n `1369`
- 1h: commodity avg `-0.0057` n `13`; crypto_alt avg `0.103` n `240`; crypto_major avg `0.2057` n `8`; equity avg `0.0726` n `206`; fx avg `-0.0101` n `6`; index avg `0.0024` n `27`; metal avg `0.0052` n `21`; unknown avg `131.6679` n `1223`
- 4h: commodity avg `-0.0372` n `13`; crypto_alt avg `-0.178` n `240`; crypto_major avg `-0.1852` n `8`; equity avg `0.0468` n `206`; fx avg `-0.0285` n `6`; index avg `-0.0037` n `27`; metal avg `0.0207` n `21`; unknown avg `133.4119` n `1219`
- 24h: commodity avg `-0.0686` n `13`; crypto_alt avg `-0.3188` n `240`; crypto_major avg `0.8344` n `8`; equity avg `0.7561` n `203`; fx avg `-0.0508` n `6`; index avg `0.0001` n `27`; metal avg `0.0457` n `21`; unknown avg `157.4675` n `1023`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1167`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1166`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.1003`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0944`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0935`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0882`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0877`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0869`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0788`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.078`, n `668`, weak_sample_signal
