# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T06:37:23.634075+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `73.45` - News risk is high; compare crypto drawdown vs metal/index behavior.

## Class Returns

- 15m: commodity avg `0.0034` n `13`; crypto_alt avg `-0.0669` n `239`; crypto_major avg `-0.0289` n `8`; equity avg `0.0073` n `168`; fx avg `0.0031` n `6`; index avg `-0.0011` n `27`; metal avg `-0.0014` n `20`; unknown avg `0.3429` n `1264`
- 1h: commodity avg `-0.0234` n `13`; crypto_alt avg `-0.0699` n `239`; crypto_major avg `0.3491` n `8`; equity avg `0.231` n `168`; fx avg `-0.003` n `6`; index avg `0.0282` n `27`; metal avg `0.0099` n `20`; unknown avg `0.4979` n `1230`
- 4h: commodity avg `-0.0337` n `13`; crypto_alt avg `-0.0675` n `239`; crypto_major avg `0.4569` n `8`; equity avg `0.5197` n `168`; fx avg `-0.0001` n `6`; index avg `0.0574` n `27`; metal avg `0.0359` n `20`; unknown avg `2.3122` n `1220`
- 24h: commodity avg `0.079` n `13`; crypto_alt avg `-2.1752` n `239`; crypto_major avg `-0.6593` n `8`; equity avg `0.6561` n `168`; fx avg `-0.0136` n `6`; index avg `0.0802` n `27`; metal avg `0.0596` n `20`; unknown avg `0.7436` n `1055`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1668`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1488`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1393`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1355`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0952`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0899`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0776`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.071`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0596`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.057`, n `668`, weak_sample_signal
