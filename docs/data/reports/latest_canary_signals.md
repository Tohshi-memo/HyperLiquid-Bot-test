# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T08:37:32.155009+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `70.5` - News risk is high; compare crypto drawdown vs metal/index behavior.

## Class Returns

- 15m: commodity avg `-0.0033` n `13`; crypto_alt avg `-0.0352` n `240`; crypto_major avg `-0.0686` n `8`; equity avg `0.0423` n `169`; fx avg `0.0` n `6`; index avg `0.0037` n `27`; metal avg `0.0118` n `21`; unknown avg `0.1571` n `1278`
- 1h: commodity avg `-0.0096` n `13`; crypto_alt avg `-0.3455` n `240`; crypto_major avg `-0.3559` n `8`; equity avg `-0.0441` n `169`; fx avg `-0.001` n `6`; index avg `0.001` n `27`; metal avg `0.0019` n `21`; unknown avg `0.3015` n `1226`
- 4h: commodity avg `-0.006` n `13`; crypto_alt avg `0.4619` n `240`; crypto_major avg `0.7016` n `8`; equity avg `0.4114` n `169`; fx avg `-0.0022` n `6`; index avg `0.0423` n `27`; metal avg `0.0189` n `21`; unknown avg `167.693` n `1194`
- 24h: commodity avg `0.1807` n `13`; crypto_alt avg `0.7468` n `240`; crypto_major avg `1.559` n `8`; equity avg `0.7619` n `169`; fx avg `0.0081` n `6`; index avg `0.0587` n `27`; metal avg `0.0625` n `21`; unknown avg `113.0852` n `1087`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1528`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1405`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1093`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1093`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1075`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1045`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1017`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0948`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0893`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0868`, n `668`, weak_sample_signal
